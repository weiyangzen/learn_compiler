## `sources/bpf-next/drivers/video/fbdev/omap/hwa742.c`
Purpose: external LCD controller driver for Epson HWA742, layered on top of the OMAP internal controller plus an external bus interface (`lcd_ctrl_extif`). It implements manual/auto update, tearing-sync handling, request queueing, suspend/resume, and controller timing setup.

Important symbols/configuration: register map macros for HWA742 commands; global `hwa742` state struct holding request pools, timers, timing caches, TE state, and controller pointers; `struct hwa742_request` with async completion model; `send_frame_handler()`, `create_req_list()`, and `hwa742_update_window_async()` form the update path; `calc_reg_timing()`, `calc_lut_timing()`, `setup_tearsync()`, and `calc_hwa742_clk_rates()` derive bus timing/TE parameters from hardware registers and clocks; exported controller vtable is `hwa742_ctrl`.

Dependencies/integration role: depends on `omapfb.h` abstractions, the internal controller (`int_ctrl`) for plane setup/DMA start, the external interface (`extif`) for register IO and transfer execution, Linux timer/completion/semaphore primitives, and clock API. `omapfb_main.c` can select this controller when platform data names `"hwa742"`.

Risks: heavy global mutable state, no instance scoping; many `BUG_ON()` paths assume pools/lists/timing invariants always hold; request processing deliberately reserves IRQ-only slots, so starvation logic matters; timing math mixes ps, kHz, and integer division and can truncate; panel initialization assumes bootloader already configured PLL and controller revision.

Study notes: read this together with `sossi.c`, `lcdc.c`, and `omapfb_main.c`; the key design is “internal LCD DMA feeds external controller window updates”, not a standalone scanout engine.

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_ams_delta.c`
Purpose: board-specific LCD panel support for the Amstrad E3/Delta, combining an `lcd_class_device` backlight/power shim with a simple `lcd_panel` registration.

Important symbols/configuration: `ams_delta_lcd` packs contrast bits plus `AMS_DELTA_LCD_POWER`; `ams_delta_lcd_set_power()` toggles OMAP PWL registers; `ams_delta_lcd_set_contrast()` writes PWM level; `ams_delta_panel` defines fixed geometry/timings and enable/disable GPIO sequence via `gpiod_vblen`/`gpiod_ndisp`.

Dependencies/integration role: uses OMAP1 IO helpers (`omap_writeb()` to `OMAP_PWL_*`), optional `CONFIG_LCD_CLASS_DEVICE`, GPIO descriptors, and `omapfb_register_panel()`. Probe registers the panel and optionally an LCD class device named `"omapfb"`.

Risks: global static GPIO/device state means only one instance is expected; contrast writes are accepted even if power is off; timing values are hard-coded and not DT-driven.

Study notes: this is one of the old board-file era panels, much thinner than the controller code; compare with `lcd_palmte.c` for the minimal pure-panel variant.

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.c`
Purpose: low-level OMAP1 LCD DMA support shared by the internal LCD controller and external controller paths. It programs LCD DMA descriptors/registers, supports OMAP1510 and OMAP1610 variants, and exposes exported helper APIs.

Important symbols/configuration: global `lcd_dma` state tracks reservation, callback, geometry, rotation/mirror/scaling, and controller mode; `omap_set_lcd_dma_b1*()` setters populate state; `set_b1_regs()` translates logical framebuffer layout into top/bottom addresses plus element/frame increments; `omap_request_lcd_dma()`, `omap_setup_lcd_dma()`, `omap_enable_lcd_dma()`, and `omap_stop_lcd_dma()` are the main lifecycle; `lcd_dma_irq_handler()` delivers block completion on OMAP16xx.

Dependencies/integration role: depends on `lcd_dma.h` register definitions, `lcdc.h`, OMAP SoC helpers/macros (`cpu_is_omap15xx/16xx`), and IRQ `INT_DMA_LCD`. `lcdc.c` is the main consumer; `sossi.c` uses the exported enable/stop APIs.

Risks: many unsupported combinations trigger `BUG()` instead of graceful failure; state is singleton and minimally locked; register programming is architecture-specific and assumes precise address semantics, including the OMAP1510 `bottom += 2` quirk for 32-bit transfers.

Study notes: `PIXADDR`/`PIXSTEP` inside `set_b1_regs()` are the core of rotation/mirror logic; understanding those formulas is key to the transform model.

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_dma.h`
Purpose: register and API header for OMAP1 LCD DMA support.

Important symbols/configuration: base addresses and per-register offsets for OMAP1510 and OMAP1610 LCD DMA blocks; block-number enum; exported function declarations for reservation, setup, controller mode, and geometry/transform setters.

Dependencies/integration role: consumed by `lcd_dma.c`, `lcdc.c`, and `sossi.c`. It is hardware-facing ABI within this driver subset.

Risks: raw physical register constants make this tightly coupled to OMAP1 MMIO layout; no abstraction for newer SoCs.

Study notes: pair this with `set_b1_regs()` in `lcd_dma.c` and `setup_lcd_dma()` in `lcdc.c` to see how the header-level API maps to actual register writes.

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_mipid.c`
Purpose: SPI-driven panel driver for MIPI DBI-C / DCS compatible LCDs on OMAP1-era omapfb, with bootloader state detection, backlight callbacks, test support, and periodic ESD monitoring/recovery.

Important symbols/configuration: `struct mipid_device` carries SPI device, panel struct, mutex, reset GPIO, ESD work, and saved backlight state; `mipid_transfer()` implements 9-bit command/data SPI protocol; `send_init_string()`, `set_sleep_mode()`, and `set_display_state()` manage DCS state; `mipid_run_test()` uses `omapfb_write_first_pixel()` plus readback commands; `ls041y3_esd_check_*()` implement panel-specific diagnostics and recovery; `mipid_detect()` maps display IDs to `"lph8923"` or `"ls041y3"` and enables ESD logic.

Dependencies/integration role: depends on platform data `struct mipid_platform_data` for backlight hooks/data line count, SPI core, GPIO reset line, and omapfb panel registration. This is an omapfb panel, not a DRM panel.

Risks: manual `kzalloc_obj(*md)` plus an early `gpiod_get()` failure path leaks `md`; SPI framing is panel-specific and relies on 9-bit transfers; ESD recovery issues sleep commands from a workqueue and assumes controller responsiveness; `read_first_pixel()` only supports 16/24 data lines and `BUG()`s otherwise.

Study notes: this driver mixes transport control, panel init, health checking, and user-visible test interfaces in one file; compare with the newer omap2 panel drivers, which separate DSS transport more cleanly.

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_palmte.c`
Purpose: minimal board-specific panel description for Palm Tungsten E.

Important symbols/configuration: `palmte_panel` provides fixed TFT geometry, polarities, and timing numbers; probe only calls `omapfb_register_panel()`.

Dependencies/integration role: no private runtime state, no GPIO/backlight hooks; relies entirely on omapfb core and board platform device naming (`lcd_palmte`).

Risks: all timings and signal flags are hard-coded; no disable/remove logic beyond module framework defaults.

Study notes: useful baseline for what the omapfb core requires from the simplest possible panel.

## `sources/bpf-next/drivers/video/fbdev/omap/lcdc.c`
Purpose: OMAP1 internal LCD controller implementation, including palette handling, LCD DMA orchestration, controller IRQ handling, VRAM/palette allocation, update-mode transitions, and the `omap1_int_ctrl` controller vtable.

Important symbols/configuration: global `lcdc` struct tracks update mode, framebuffer geometry, color mode, palette buffer, IRQ completions, clock, DMA callback, and allocated VRAM; `setup_lcd_dma()` converts fbdev state into LCD DMA programming; `omap_lcdc_setup_plane()` validates plane/channel and derives palette/bpp mode; `load_palette()` performs a DMA palette load with IRQ completion; `setup_regs()` writes LCDC timing/control registers from `lcd_panel`; `omap_lcdc_set_update_mode()` enables auto-update scanout for internal mode; `omap_lcdc_init()` allocates clocks/IRQ/DMA/VRAM.

Dependencies/integration role: consumes `lcd_dma.c` APIs, `lcdc.h` register constants, `omapfb.h` panel/controller abstractions, and kernel DMA-coherent allocation. `omapfb_main.c` picks `omap1_int_ctrl` when controller name is `"internal"`.

Risks: singleton global state and many `BUG()`s on unsupported modes; only one plane supported; internal controller mode only handles auto-update, while external/manual flows are delegated elsewhere; palette and framebuffer are allocated from WC DMA memory, so alignment/size assumptions matter.

Study notes: this file is the bridge between generic fbdev mode setting and OMAP1 hardware; read `omap_lcdc_setup_plane()` and `setup_lcd_dma()` together to understand how color format and rotation affect DMA programming.

## `sources/bpf-next/drivers/video/fbdev/omap/lcdc.h`
Purpose: OMAP1 LCDC register definitions and internal controller exports.

Important symbols/configuration: MMIO addresses for LCDC control/timing/status registers; status/IRQ/control bit macros; declarations for DMA callback registration and `omap1_int_ctrl`.

Dependencies/integration role: used by `lcdc.c`, `lcd_dma.c`, and `sossi.c`.

Risks: raw constants bind the implementation to OMAP1 register layout; no namespacing beyond this driver family.

Study notes: status/IRQ bit definitions are directly reflected in `lcdc_irq_handler()` reset/completion logic.

## `sources/bpf-next/drivers/video/fbdev/omap/omapfb.h`
Purpose: central private header for the old OMAP fbdev stack. It defines panel/controller/extif interfaces, device state, memory region structures, notifier plumbing, and several OMAP LCDC-specific signal flags.

Important symbols/configuration: `struct lcd_panel`, `struct lcd_ctrl_extif`, `struct lcd_ctrl`, `struct omapfb_device`, `struct omapfb_plane_struct`, and `struct extif_timings`; flags like `OMAP_LCDC_PANEL_TFT`, `OMAP_LCDC_SIGNAL_MASK`, and event codes `OMAPFB_EVENT_READY`/`DISABLED`.

Dependencies/integration role: shared by all OMAP1-side files in this subset. It is effectively the internal ABI between panel drivers, controller drivers, and the omapfb core.

Risks: broad interface surface with many optional callbacks and mixed responsibilities; some semantics are historical and awkward, e.g. `format_used` workaround and controller methods that are NULL depending on mode.

Study notes: understanding `lcd_panel` vs `lcd_ctrl` vs `lcd_ctrl_extif` is prerequisite for reading the rest of the OMAP1 stack.

## `sources/bpf-next/drivers/video/fbdev/omap/omapfb_main.c`
Purpose: core omapfb driver for OMAP1-style framebuffer devices. It binds platform device + panel + controller, manages fb_info instances, ioctls/sysfs, mode setting, memory sizing, notifier clients, blanking, and module parameters.

Important symbols/configuration: global defaults from module params (`def_vram`, `def_vxres`, `def_rotate`, `manual_update`); `ctrls[]` includes `omap1_int_ctrl` and optional `hwa742_ctrl`; `ctrl_init()`, `ctrl_change_mode()`, and `omapfb_do_probe()` drive the lifetime; `set_fb_var()` and `set_color_mode()` validate/translate fb_var into omapfb color formats; ioctl dispatcher exposes OMAPFB-specific ops like update-window, plane setup, memory setup, color key, and tests; sysfs groups expose caps/panel/controller/backlight info.

Dependencies/integration role: consumes `omapfb.h`, `lcdc.h`, platform data (`ctrl_name`), notifier chains, and the registered `lcd_panel`. It is the top-level fbdev-facing integration point for the older OMAP display stack.

Risks: many global singletons (`fbdev_pdev`, `fbdev_panel`, `omapfb_dev`) imply only one active instance; state machine cleanup is manual and fragile; some user input paths return errors but still mutate inputs; old-style fbdev ioctl/API surface is large and sparsely validated.

Study notes: `omapfb_do_probe()` is the best entry point for architecture; follow it through controller init, plane init, `ctrl_change_mode()`, update mode, and panel enable.

## `sources/bpf-next/drivers/video/fbdev/omap/sossi.c`
Purpose: OMAP1 SoSSI external interface implementation used by external LCD controllers such as HWA742. It translates generic `lcd_ctrl_extif` timing/IO operations into SoSSI register programming and coordinates DMA-triggered data transfers with optional tearing-sync.

Important symbols/configuration: global `sossi` state holds base MMIO, functional clock, access timing tables, TE mode/line, DMA callback bridge, and pending-vsync count; `sossi_convert_timings()`/`sossi_set_timings()` map `extif_timings` into SoSSI TW0/TW1/div values; `sossi_write_command()`, `sossi_write_data()`, `sossi_read_data()` implement command/data phases; `sossi_transfer_area()` primes a DMA-backed pixel burst and optionally defers actual DMA start until TE IRQ; `sossi_dma_callback()` chains LCDC DMA completion back to higher layers; exported interface object is `omap1_ext_if`.

Dependencies/integration role: depends on `lcd_dma.c` exported APIs, `lcdc.h` DMA callback registration, OMAP clocks/MMIO, and external IRQ `fbdev->ext_irq` for TE matching. `hwa742.c` uses it through `lcd_ctrl_extif`.

Risks: singleton hardware state, direct MMIO ioremap, manual clock enable/disable around nearly every transfer, and some failure paths not fully unwound (`request_irq()` acquired in init, but cleanup does not free it); timing conversion rejects out-of-range values with `-1`, so upstream timing search is sensitive.

Study notes: the design is split cleanly: SoSSI handles bus semantics, LCD DMA supplies data, and the external controller driver decides windowing and TE policy.

## `sources/bpf-next/drivers/video/fbdev/omap2/Kconfig`
Purpose: top-level Kconfig gate for omap2+ fbdev support.

Important symbols/configuration: only includes the omap2 fbdev subtree if `OF && (ARCH_OMAP2PLUS || COMPILE_TEST)`.

Dependencies/integration role: hooks `drivers/video/fbdev/omap2/omapfb/Kconfig` into the kernel config tree.

Risks: OF is mandatory here, so non-DT omap2+ fbdev configurations are intentionally excluded.

Study notes: this file is just the menu entry gate; real options live below.

## `sources/bpf-next/drivers/video/fbdev/omap2/Makefile`
Purpose: build entry for the omap2+ fbdev subtree.

Important symbols/configuration: always descends into `omapfb/` with `obj-y += omapfb/`.

Dependencies/integration role: ties the directory into the kernel build when parent selection includes it.

Risks: none beyond subtree-level build coupling.

Study notes: trivial but confirms omap2 fbdev is organized as its own submodule tree.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Kconfig`
Purpose: main Kconfig for OMAP2+ framebuffer support.

Important symbols/configuration: `FB_OMAP2` depends on `FB`, `GPIOLIB`, and `DRM_OMAP = n`; selects `FB_OMAP2_DSS`, optional `OMAP2_VRFB`, and `FB_IOMEM_HELPERS`; `FB_OMAP2_DEBUG_SUPPORT` toggles debug output; `FB_OMAP2_NUM_FBS` controls number of framebuffers; includes `dss/Kconfig` and `displays/Kconfig`.

Dependencies/integration role: configures the newer DSS-based fbdev stack rather than the OMAP1 custom controller stack.

Risks: mutual exclusion with DRM OMAP is explicit; framebuffer count range may exceed actual overlay availability on some systems if misconfigured.

Study notes: this is the root of the newer architecture: DSS core plus display drivers.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Makefile`
Purpose: build recipe for OMAP2+ fbdev core and subdirectories.

Important symbols/configuration: conditionally builds `vrfb.o`; always descends into `dss/` and `displays/`; `omap2fb.o` is linked from `omapfb-main.o`, `omapfb-sysfs.o`, and `omapfb-ioctl.o` when `CONFIG_FB_OMAP2` is set.

Dependencies/integration role: shows the omap2 fbdev core is split from display/encoder support.

Risks: none in-code; useful for linkage topology.

Study notes: only the display-side files are visible in this prompt; DSS core and omap2fb main implementation are elsewhere.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Kconfig`
Purpose: Kconfig menu for omap2 DSS panel, connector, and encoder drivers.

Important symbols/configuration: tristate entries for analog/DVI/HDMI connectors, several panel drivers, and encoder chips; many depend on `SPI`, `I2C`, or `BACKLIGHT_CLASS_DEVICE`; several disable themselves when corresponding DRM panel/bridge drivers are enabled.

Dependencies/integration role: drives which display-side modules in `displays/Makefile` are built.

Risks: coexistence guards with DRM are per-driver and may diverge over time; help text documents intended hardware pairings.

Study notes: this menu makes the omap2 fbdev display layer look much closer to the later DRM component split: panel, connector, bridge/amplifier, transport.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Makefile`
Purpose: build list for omap2 DSS display-side drivers.

Important symbols/configuration: maps each Kconfig symbol to its object file.

Dependencies/integration role: straightforward glue from configuration to compilation.

Risks: none.

Study notes: the list matches the panel/encoder/connector separation seen in the source files.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-analog-tv.c`
Purpose: OF-only analog TV connector wrapper that exposes a DSS display endpoint backed by an upstream VENC/ATV source.

Important symbols/configuration: `panel_drv_data` stores downstream `dssdev`, upstream `in`, current timings, and optional legacy polarity flag; default timings are PAL-like interlaced `tvc_pal_timings`; ops proxy `connect`, `enable`, `set_timings`, `get/set_wss`, and timing validation to `in->ops.atv`.

Dependencies/integration role: uses `omapfb_dss.h` display model, `omapdss_of_find_source_for_first_ep()`, and `omapdss_register_display()`. It registers a sink display, not an output bridge.

Risks: non-DT path immediately returns `-ENODEV`, but `tvc_enable()` still contains a legacy non-OF branch; timing defaults are fixed to PAL unless changed later.

Study notes: this file is mostly a pass-through adapter that materializes a connector in the DSS graph.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-dvi.c`
Purpose: generic DVI connector sink for the omap2 DSS stack, with optional DDC/EDID reading over an I2C adapter described in DT.

Important symbols/configuration: `dvic_default_timings` are VGA-like; `dvic_ddc_read()` performs repeated-start DDC transactions with retries; `dvic_read_edid()` reads one or two EDID blocks depending on extension count; `dvic_detect()` uses DDC readability as presence detection.

Dependencies/integration role: proxies enable/timing ops to an upstream DVI-capable DSS device (`in->ops.dvi`), gets source device from OF graph, and optionally acquires `ddc-i2c-bus` from DT.

Risks: detection via DDC read can misclassify passive/no-DDC setups; if no I2C adapter exists, detect returns true and EDID read returns `-ENODEV`; only up to two EDID blocks are read.

Study notes: good example of connector logic distinct from encoder logic; compare with `connector-hdmi.c`, which delegates EDID down to HDMI transport.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-hdmi.c`
Purpose: HDMI connector sink for DSS, optionally with a GPIO-based HPD detect path.

Important symbols/configuration: `hdmic_default_timings` are 640x480 HDMI-safe defaults; ops mostly forward to `in->ops.hdmi` for connect/enable/timings/EDID/infoframe/HDMI-mode; `hdmic_detect()` prefers `hpd_gpio` if present, else upstream detect.

Dependencies/integration role: OF-only driver that finds its upstream HDMI source in the DSS graph and registers a display object via `omapdss_register_display()`.

Risks: HPD GPIO is optional, so detection semantics vary by platform; the driver does not itself debounce HPD or manage interrupts.

Study notes: unlike the DVI connector, HDMI-specific control surfaces like AVI infoframes and HDMI-vs-DVI mode are part of the connector-visible API here.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-opa362.c`
Purpose: bridge/output driver for a TI OPA362 analog video amplifier controlled by a GPIO.

Important symbols/configuration: `panel_drv_data` holds upstream ATV source and optional `enable_gpio`; `opa362_atv_ops` implement connect/disconnect/enable/disable/timing proxying; `opa362_set_type()` warns unless type is composite.

Dependencies/integration role: OF-only, registers an output via `omapdss_register_output()`, not a display. It sits between an upstream ATV source and a downstream connector/display in the DSS graph.

Risks: limited functionality by design; no timing defaults of its own; uses `WARN_ON` rather than hard failure for type mismatch.

Study notes: compare with `encoder-tfp410.c` and `encoder-tpd12s015.c` to see the DSS distinction between “output bridge” and “terminal connector”.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tfp410.c`
Purpose: DSS output bridge for the TFP410 DPI-to-DVI encoder.

Important symbols/configuration: `tfp410_dvi_ops` proxy connect/enable/timing flows to upstream DPI source; `pd_gpio` controls powerdown, active high; `tfp410_fix_timings()` forces polarity/edge settings expected by the chip.

Dependencies/integration role: OF-only, finds upstream DPI source via DSS graph, registers an output (`omapdss_register_output()`), and exposes DVI-style ops to downstream consumers.

Risks: `data_lines` exists in state but is never populated in visible code, so panel/DT-based lane width configuration is incomplete here; timing fields are silently rewritten by `tfp410_fix_timings()`.

Study notes: this is a classic bridge-driver pattern: normalize timings to hardware constraints, then proxy transport enablement.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tpd12s015.c`
Purpose: HDMI bridge/protection chip driver for TPD12S015, handling charge-pump/HPD/level-shifter GPIO choreography around an upstream HDMI source.

Important symbols/configuration: three GPIOs model charge pump + HPD (`ct_cp_hpd_gpio`), level shifter enable (`ls_oe_gpio`), and hotplug detect (`hpd_gpio`); `tpd_read_edid()` only enables the level shifter during EDID reads when HPD is high; HDMI ops proxy timing/infoframe/HDMI-mode to upstream source.

Dependencies/integration role: OF-only, registers an HDMI output in the DSS graph via `omapdss_register_output()` and sits between an upstream HDMI source and connector.

Risks: GPIO acquisition uses unnamed index-based lookups, so DT ordering is ABI; no debounce or interrupt handling for HPD; assumes upstream HDMI ops exist and are valid.

Study notes: unlike the passive connector drivers, this one actively sequences board-level signal conditioning hardware.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dpi.c`
Purpose: generic DT-described DPI panel driver for DSS.

Important symbols/configuration: parses `panel-timing` from OF using `of_get_display_timing()` plus `videomode_to_omap_video_timings()`; optional `enable_gpio`; ops just proxy connect/enable/disable/timing validation to an upstream DPI source while holding a local copy of `videomode`.

Dependencies/integration role: OF-only DSS display registration via `omapdss_register_display()`, using graph endpoint lookup for its source.

Risks: `data_lines` exists but is never populated from DT in visible code; panel behavior beyond GPIO enable is not modeled.

Study notes: this is the canonical simple panel in the newer stack: timings from DT, no bus-side command channel.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dsi-cm.c`
Purpose: generic DSI command-mode panel driver for DSS, with DCS command helpers, TE-based updates, ULPS power management, backlight integration, sysfs diagnostics, memory read, and reset/recovery flows.

Important symbols/configuration: `panel_drv_data` is large and stateful, tracking DSI channel, backlight device, TE GPIO, ULPS timers, mutex, and update atomics; `dsicm_power_on()/power_off()` implement DSI bring-up and DCS init; `dsicm_update()` issues full-window updates and coordinates framedone callbacks or external TE IRQ start; `_dsicm_enable_te()`, `dsicm_enter_ulps()/exit_ulps()`, and `dsicm_memory_read()` expose advanced DSI behaviors; sysfs attributes report DSI error count, panel HW revision, and ULPS state/timeout.

Dependencies/integration role: depends on `omapfb_dss.h` DSI ops, `mipi_display.h` DCS constants, optional backlight framework, GPIO reset/TE lines, delayed work, and OF graph binding. It registers a DSS display with manual-update and tear-elimination capabilities.

Risks: complex state machine with multiple async domains (IRQ, workqueue, backlight ops, bus lock); some fields like `use_dsi_backlight` and `pin_config` are present but not visibly populated from DT here; update path currently resets window to full panel every frame despite parameters; recovery often falls back to hard reset.

Study notes: this is the richest file in the subset; read it as a DSI transport/panel-management example rather than a generic framebuffer panel.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-lgphilips-lb035q02.c`
Purpose: SPI-initialized DPI panel driver for the LG.Philips LB035Q02.

Important symbols/configuration: `lb035q02_timings` define the panel mode; `lb035q02_write_reg()` uses a two-transfer SPI message to write register index then value; `init_lb035q02_panel()` sends the hard-coded datasheet init sequence; enable/disable proxy timing and power GPIO to upstream DPI source.

Dependencies/integration role: OF-only SPI driver, finds upstream DSS source from DT, optional enable GPIO, registers as a DSS display.

Risks: init sequence return values are ignored in `init_lb035q02_panel()` and during connect; SPI protocol is panel-specific and magic-number heavy; `data_lines` exists but is not filled here.

Study notes: this pattern differs from `panel-dpi.c` by adding a sideband SPI init channel before normal DPI scanout.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-nec-nl8048hl11.c`
Purpose: SPI-configured DPI panel driver for NEC NL8048HL11, including a long initialization register table and PM suspend/resume hooks.

Important symbols/configuration: `nec_8048_init_seq[]` is the panel register script; `nec_8048_spi_send()` packs register/data into a 32-bit SPI word; `init_nec_8048_wvga_lcd()` replays the sequence; `nec_8048_panel_timings` define the WVGA mode; PM hooks send sleep/reinit commands on suspend/resume.

Dependencies/integration role: OF-only SPI driver, upstream DSS DPI source via graph lookup, reset GPIO, and DSS display registration.

Risks: init happens in probe before allocation/registration success, so partial-failure cleanup leaves panel touched; comments note existing DT reset polarity is incorrect and code compensates; SPI writes log but mostly ignore individual errors.

Study notes: this is another “DPI data path + SPI control path” panel, but with explicit PM behavior absent from some peers.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sharp-ls037v7dw01.c`
Purpose: DPI panel driver for Sharp LS037V7DW01 with regulator and multiple board-control GPIOs.

Important symbols/configuration: `sharp_ls_timings` define 480x640 mode; probe acquires `envdd` regulator and GPIOs for reset, enable/init, and mode/orientation (`mo`, `lr`, `ud`); enable powers regulator, enables DPI source, waits, then releases reset and asserts init; disable reverses that with required delays.

Dependencies/integration role: OF-only DSS display registration; proxies timings and enablement to upstream DPI source while sequencing board controls locally.

Risks: helper `sharp_ls_get_gpio_of()` ignores its `val` argument and always requests `GPIOD_OUT_LOW`, so intended default-output semantics are not expressed; orientation/mode GPIOs are acquired but never explicitly driven in visible code; regulator disable is called unconditionally on enable failure path.

Study notes: compared with simpler DPI panels, this one shows richer board-level sideband control but still no command bus.
