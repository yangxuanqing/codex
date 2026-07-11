---
name: java-minecraft-dev
description: >-
  Expert-level Minecraft Java mod development assistant for Forge 1.16-1.21+.
  Use when the user asks to: (1) create or debug Forge/Fabric mods,
  (2) diagnose mod crashes from logs or crash reports,
  (3) add networking (SimpleChannel), GUI screens, commands, or custom content,
  (4) build a Forge MDK project via Gradle and deploy the JAR,
  (5) modify accessory/armor item properties or tooltips,
  (6) distinguish Java Edition from Bedrock Edition behaviors,
  (7) convert mods between Forge versions,
  (8) optimize mod performance for low-end PCs.
  Triggers on files like build.gradle, mods.toml, gradlew,
  and any Java source under src/main/java.
---

# Java Minecraft Mod Development Skill

## Workflow

Every task follows this sequence:

1. **Read source** - Locate and read relevant files (Java sources, mods.toml, uild.gradle, crash reports).
2. **Confirm scope** - State exactly what will be changed and what will not.
3. **Apply changes** - Edit files in-place via pply_patch.
4. **Build to verify** - Run gradlew build --console=plain and report results.
5. **Report output** - Print the path to the JAR in uild/libs/.

## Project Structure (Forge 1.20.1)

`
src/main/java/com/example/mod/
  ├── ModMain.java              # @Mod class, @SubscribeEvent, init
  ├── network/                  # Networking layer
  │   ├── ModChannel.java       # SimpleChannel setup
  │   └── messages/             # Message classes (encode/decode/handle)
  ├── command/                  # Commands
  ├── screen/                   # GUI screens (@OnlyIn Dist.CLIENT)
  ├── item/                     # Custom items
  ├── block/                    # Custom blocks
  └── event/                    # Event handlers
src/main/resources/
  ├── META-INF/mods.toml        # Mod metadata (UTF-8 NO BOM!)
  ├── pack.mcmeta               # Resource pack metadata
  └── assets/<modid>/
      ├── lang/zh_cn.json
      └── lang/en_us.json
`

## Forge 1.20.1 API Reference

### Mod Initialization

`java
@Mod(ModInfo.ID)
public class ModMain {
    public ModMain() {
        // Register events, registries, networking
        MinecraftForge.EVENT_BUS.register(this);
        ModChannel.init();
    }
    
    @SubscribeEvent
    public void onRegisterItems(RegisterItemsEvent event) { /* ... */ }
}
`

### Deferred Register (Preferred)

`java
public class ModItems {
    public static final DeferredRegister<Item> ITEMS =
        DeferredRegister.create(ForgeRegistries.ITEMS, MOD_ID);

    public static final RegistryObject<Item> EXAMPLE_ITEM =
        ITEMS.register("example_item", () -> new Item(new Item.Properties()));
}
`

### Networking (SimpleChannel)

`java
public class ModChannel {
    public static final SimpleChannel CHANNEL = NetworkRegistry.newSimpleChannel(
        new ResourceLocation("modid"),
        () -> "1",
        s -> true, s -> true
    );
    
    public static void init() {
        CHANNEL.registerMessage(0, OpenGuiMsg.class,
            OpenGuiMsg::encode, OpenGuiMsg::decode, OpenGuiMsg::handle);
    }
}

// Message class
public class OpenGuiMsg {
    public static void encode(OpenGuiMsg msg, FriendlyByteBuf buf) {}
    public static OpenGuiMsg decode(FriendlyByteBuf buf) { return new OpenGuiMsg(); }
    public static void handle(OpenGuiMsg msg, Supplier<NetworkEvent.Context> ctx) {
        ctx.get().enqueueWork(() -> {
            Minecraft.getInstance().setScreen(new MyScreen());
        });
        ctx.get().setPacketHandled(true);
    }
}

// Send from server
CHANNEL.send(PacketDistributor.PLAYER.with(() -> serverPlayer), new OpenGuiMsg());
`

### Event Handler

`java
@Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD)
public class ModEvents {
    @Mod.EventBusSubscriber(modid = MOD_ID)
    public static class ClientEvents {
        @SubscribeEvent
        public static void onClientSetup(FMLClientSetupEvent event) {
            // Client-side init
        }
    }
}
`

### Command Registration

`java
@Mod.EventBusSubscriber(bus = Mod.EventBusSubscriber.Bus.FORGE)
public class ModCommands {
    @SubscribeEvent
    public static void onRegisterCommands(RegisterCommandsEvent event) {
        event.getDispatcher().register(
            Commands.literal("mycommand")
                .requires(s -> s.hasPermission(2))
                .executes(ctx -> {
                    ServerPlayer player = ctx.getSource().getPlayerOrException();
                    ModChannel.CHANNEL.send(
                        PacketDistributor.PLAYER.with(() -> player),
                        new OpenGuiMsg()
                    );
                    return Command.SINGLE_SUCCESS;
                })
        );
    }
}
`

### GUI Screen (Client-Only)

`java
@OnlyIn(Dist.CLIENT)
public class MyScreen extends Screen {
    protected MyScreen() {
        super(Component.translatable("mygui.screen.title"));
    }
    
    @Override
    protected void init() {
        this.addRenderableWidget(Button.builder(
            Component.literal("Close"),
            b -> minecraft.setScreen(null)
        ).bounds(x, y, w, h).build());
    }
    
    @Override
    public void render(GuiGraphics gg, int mx, int my, float pt) {
        gg.fill(0, 0, width, height, 0x70000000); // dim bg
        gg.fill(px, py, px+pw, py+ph, 0xFFFAF5);  // panel
        super.render(gg, mx, my, pt);
    }
    
    @Override
    public boolean keyPressed(int keyCode, int scanCode, int modifiers) {
        if (keyCode == 256) { minecraft.setScreen(null); return true; }
        return super.keyPressed(keyCode, scanCode, modifiers);
    }
}
`

### Capability Attachment

`java
@SubscribeEvent
public static void onAttachCapabilities(AttachCapabilitiesEvent<Entity> event) {
    if (event.getObject() instanceof Player player && !player.level.isClientSide) {
        event.addCapability(new ResourceLocation(MOD_ID, "player_data"),
            new Storage());
    }
}
`

## Accessory / Item Tooltip and Property Editing

- Registry names use ResourceLocation(modId, "item_name").
- Tooltip localization keys follow item.<modId>.<registryName>.tooltip.
- Colored tooltip lines:

`java
default.addTooltipLines(player, flag);
Component text = Component.translatable("item.example.accessory.desc")
    .withStyle(ChatFormatting.GOLD);
default.add(text, flag);
`

- Modify item properties:

`java
item.setCreativeTab(CreativeModeTabs.COMBAT);
item.setRarity(Rarity.RARE);
`

## Gradle Build

Standard build command (from project root):

`ash
./gradlew build --console=plain
`

On Windows PowerShell:

`powershell
.\gradlew.bat build --console=plain
`

Expected JAR output: uild/libs/<artifactId>-<version>.jar

Key files to inspect:
- uild.gradle - Java version, dependencies, mixin config.
- settings.gradle - Included projects.
- src/main/resources/META-INF/mods.toml - Mod metadata.
- gradle.properties - Forge mappings, MCP versions.

Build configuration:

`groovy
java.toolchain.languageVersion = JavaLanguageVersion.of(17)
minecraft {
    runs {
        client { workingDirectory project.file('run') }
        server { args '--nogui' }
    }
}
dependencies {
    minecraft "net.minecraftforge:forge:-"
}
`

## Common Forge Version Differences

| Feature | 1.20.1 | 1.21+ |
|---------|--------|-------|
| Font API | guiGraphics.drawString() | guiGraphics.drawString() |
| ESC key | Hardcoded 256 | Screen.KEY_ESCAPE |
| Open screen | minecraft.setScreen() | minecraft.setScreen() |
| EventBus | Bus.FORGE for commands | Same |
| TOML | modLoader="javafml" | Same |

## Java Edition vs Bedrock Edition

| Aspect | Java Edition | Bedrock Edition |
|--------|-------------|-----------------|
| Language | Java | C++ |
| Modding | Forge / Fabric / NeoForge | Add-ons (behavior/resource packs) |
| Networking | Minecraft protocol (Java) | RCON / WebSocket |
| Registries | DeferredRegister | N/A (dynamic) |
| Capability system | ICapabilityProvider | Component-based |

Never mix Java Edition modding patterns with Bedrock concepts.

## Critical Gotchas

1. **NO BOM in any text file** (mods.toml, .java, .json) - causes Forge crash
2. **PowerShell escaping** - @"..."@ strings corrupt double quotes in TOML
3. **Server-to-Client requires networking** - commands run on server, GUI is client-only
4. **@OnlyIn(Dist.CLIENT)** - screens must not be instantiated on server
5. **Event bus targeting** - RegisterCommandsEvent needs Bus.FORGE, not Bus.MOD
6. **Chinese characters in TOML** - use en_us.json + zh_cn.json instead

## CozyUI Color Palette

`java
private static final int PANEL_BG     = 0xFFFAF5;  // warm beige
private static final int BORDER       = 0xE8DDD0;  // soft tan
private static final int TEXT         = 0x3D3024;  // dark brown
private static final int TEXT_DIM     = 0x8A7D72;  // muted brown
private static final int START_BG     = 0x6BAA6B;  // soft green
private static final int CANCEL_BG    = 0xCC6666;  // soft red
private static final int PAUSE_BG     = 0xAAAAAA;  // gray
`

## Debugging Checklist

- [ ] mods.toml is UTF-8 without BOM?
- [ ] Event bus uses correct Bus.FORGE or Bus.MOD?
- [ ] Client-only code annotated with @OnlyIn(Dist.CLIENT)?
- [ ] Network packets sent from server to client correctly?
- [ ] PacketDistributor.PLAYER.with(() -> player) used?
- [ ] Build succeeds with gradle clean build?
- [ ] JAR deployed to correct mods folder?
- [ ] Minecraft fully closed before replacing JAR?

## Crash Diagnosis

When given a crash report or latest.log:

- Parse the stack trace to find the root-cause class/method.
- Check common Forge 1.20.1 pitfalls:
  - Missing @ObjectHolder or DeferredRegister registration.
  - Registry name conflicts (duplicate mod IDs, duplicate registry names).
  - Incorrect mods.toml dependencies or modLoader.
  - Client/server side mismatch - @OnlyIn(Dist.CLIENT) on server-only code.
  - Null capability provider or missing ttachCapabilities.
- Propose a minimal fix; never rewrite entire classes unless necessary.

## Optimization Tips

- Profile with Spark or VisualVM to find hot methods.
- Batch chunk data transfers via network packets.
- Use @Shadow mixins sparingly; prefer vanilla extension points.
- Pre-generate static data (textures, configs) at startup, not per-tick.
- For low-end PCs: reduce render distance, disable VBOs if needed, minimize entity counts.
