## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sony-acx565akm.c`
Purpose: SPI-controlled OMAP DSS panel driver for Sony ACX565AKM and a few ID-compatible variants on an SDI input path, with backlight and CABC support.

Important symbols/configuration: `struct panel_drv_data` owns DSS device state, SPI handle, reset GPIO, timings, boot-detected panel capabilities (`has_bc`, `has_cabc`), guard timers, and backlight device. `acx565akm_panel_timings` is the default 800x480 mode. `acx565akm_transfer()` implements the panel’s unusual 9/10-bit SPI framing, including dummy-clock handling for reads. Power sequencing is centered in `set_sleep_mode()`, `acx565akm_panel_power_on()`, and `acx565akm_panel_power_off()`. Sysfs attributes `cabc_mode` and `cabc_available_modes` expose content-adaptive backlight control.

Dependencies: Linux SPI, GPIO descriptor, backlight, OF, scheduler/jiffies APIs, and OMAP DSS SDI ops (`connect`, `enable`, `set_timings`, `set_datapairs`, `disable`). Uses `omapdss_of_find_source_for_first_ep()` and `omapdss_register_display()` for graph integration.

Integration role: Bridges DT-described SPI panel hardware into the OMAP DSS display model. It can inherit a bootloader-enabled panel, detect the exact panel ID, register a backlight device, and surface a display endpoint to the DSS core.

Risks: The driver depends on strict timing gaps between reset/sleep commands; failures here likely produce flaky bring-up. The reset GPIO polarity comment shows real DT compatibility baggage. `sysfs_remove_group()` is called unconditionally in remove and on some error paths even when CABC may not exist, so cleanup assumptions matter. SPI transfer helpers log but generally do not propagate low-level read/write failures except in higher-level probe/enable stages.

Study notes: Follow the probe path first: OF source lookup -> reset GPIO -> boot-state detection -> panel ID -> backlight/sysfs -> DSS registration. Then compare the boot-enabled path versus cold enable path; the driver intentionally avoids reinitializing an already-enabled panel.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td028ttec1.c`
Purpose: SPI initialization driver for the Toppoly TD028TTEC1 panel on a DPI video path.

Important symbols/configuration: `struct panel_drv_data` stores the DSS device, upstream DPI source, selected video timings, optional `data_lines`, and SPI device. `td028ttec1_panel_timings` defines 480x640 timing. `jbt_ret_write_0()`, `jbt_reg_write_1()`, and `jbt_reg_write_2()` encode the panel’s 9-bit SPI command/data protocol. `enum jbt_register` documents the panel controller register map. `td028ttec1_panel_enable()` is effectively a hard-coded register script for exiting standby, configuring panel analog/display parameters, and turning the display on.

Dependencies: Linux SPI and delay APIs plus OMAP DSS DPI ops. Device-tree integration uses `omapdss_of_find_source_for_first_ep()`; registration uses `omapdss_register_display()`.

Integration role: Acts as a simple panel-side sequencer layered on top of the generic OMAP DSS DPI manager. DSS handles pixel timing transport; this driver only pushes the controller initialization/shutdown sequence over SPI and exposes the panel as a DSS display.

Risks: Enable is a long linear script with cumulative `r |= ...`; one early transfer failure does not stop later writes, so fault localization is coarse. There is no explicit locking around enable/disable. `data_lines` exists but is never populated from the shown code, so any non-default wiring must come from unseen initialization or stays zero.

Study notes: The main value is the register programming order. Read `td028ttec1_panel_enable()` alongside the register enum; it is the panel datasheet translated almost directly into code.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td043mtea1.c`
Purpose: SPI + regulator + GPIO controlled panel driver for the TPO TD043MTEA1 on a DPI path, with sysfs-tunable mode, gamma, and mirroring.

Important symbols/configuration: `struct panel_drv_data` tracks DSS linkage, power resources (`vcc_reg`, `reset_gpio`), gamma table, panel mode, mirror flags, and suspend/resume coordination bits. `tpo_td043_timings` defines the 800x480 mode. Register bit macros `TPO_R02_*`, `TPO_R03_*`, `TPO_R04_*` describe controller fields. `tpo_td043_write()` emits 16-bit SPI register writes. `tpo_td043_write_gamma()` packs 10-bit gamma entries across registers. Sysfs attributes `vmirror`, `mode`, and `gamma` directly program controller state.

Dependencies: SPI, regulator, GPIO, sysfs, PM sleep callbacks, and OMAP DSS DPI ops. Uses OF graph source lookup and DSS display registration.

Integration role: Provides the panel-specific control plane around a DSS DPI video stream. It additionally integrates with system suspend: if SPI is suspended while the display is active, panel programming is deferred/restored through the SPI device PM callbacks rather than the normal DSS enable path.

Risks: Sysfs stores write live hardware state without explicit locking in the shown code. `mode_store` and `gamma_store` accept user input and immediately program SPI, so malformed but syntactically valid values can create panel-specific undefined behavior. Suspend handling is subtle: `tpo_td043_enable()` skips `power_on()` when `spi_suspended` is set and relies on PM resume to finish hardware programming.

Study notes: Track three control layers separately: DSS enable/disable, panel power sequencing, and SPI PM suspend/resume. The sysfs surface is unusually direct compared with the other panel drivers here.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Kconfig`
Purpose: Build-time feature switches for the OMAP DSS subsystem.

Important symbols/configuration: `FB_OMAP2_DSS` is the main tristate and selects `VIDEOMODE_HELPERS`, `FB_OMAP2_DSS_INIT`, and `HDMI`. Optional transport/output features are split into `FB_OMAP2_DSS_DPI`, `..._VENC`, `..._SDI`, `..._DSI`, and SoC-specific HDMI symbols. Debug knobs are `FB_OMAP2_DSS_DEBUG`, `..._DEBUGFS`, and `..._COLLECT_IRQ_STATS`. Runtime/performance behavior is influenced by `FB_OMAP2_DSS_MIN_FCK_PER_PCK` and `FB_OMAP2_DSS_SLEEP_AFTER_VENC_RESET`.

Dependencies: `DEBUG_FS` gates debugfs support; `COLLECT_IRQ_STATS` depends on debugfs. HDMI common support is selected by OMAP4/OMAP5-specific options.

Integration role: Controls which source files are built and which runtime branches/limits are compiled in. `CONFIG_FB_OMAP2_DSS_MIN_FCK_PER_PCK` feeds directly into pixel-clock divider search in `dispc.c`; debug options activate logging and debugfs instrumentation in `core.c` and `dispc-compat.c`.

Risks: The clock-ratio knob can make valid timings unsatisfiable if set too aggressively. Feature selection materially changes the platform driver registration array in `core.c`, so disabled transport blocks disappear entirely rather than becoming no-ops.

Study notes: Read this beside `dss/Makefile`; Kconfig names map cleanly onto object lists and conditional code paths.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Makefile`
Purpose: Object composition rules for the OMAP DSS module.

Important symbols/configuration: `omapdss-y` builds the core DSS stack from `core.o`, `dss.o`, `dss_features.o`, `dispc.o`, `dispc_coefs.o`, `display.o`, `output.o`, `dss-of.o`, `pll.o`, and `video-pll.o`, then adds the compatibility/sysfs layer (`manager*.o`, `overlay*.o`, `apply.o`, `dispc-compat.o`, `display-sysfs.o`). Feature-selected transport/output objects are added under the matching config symbols. `ccflags-$(CONFIG_FB_OMAP2_DSS_DEBUG) += -DDEBUG` enables debug logging.

Dependencies: Mirrors `Kconfig` selections exactly. `omapdss-boot-init.o` is built from `FB_OMAP2_DSS_INIT`; the main `omapdss.o` aggregates all listed objects under `FB_OMAP2_DSS`.

Integration role: Shows the subsystem split between hardware core, compatibility layer, output drivers, and debug support. It is the clearest map of what constitutes “core DSS” versus legacy/compat helpers.

Risks: Object aggregation means symbol/link dependencies are tight; conditional omissions can remove entire driver families or debug APIs. Debug logging is compile-time, not runtime-only.

Study notes: Use this as the index for source navigation. The grouping comments are meaningful and align with the architecture seen in `apply.c`, `dispc.c`, and `display*.c`.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/apply.c`
Purpose: Compatibility-layer state machine that stages overlay/manager configuration changes, writes DISPC shadow registers, and synchronizes GO/vsync/manual-update behavior.

Important symbols/configuration: `struct ovl_priv_data` and `struct mgr_priv_data` implement multi-level cached state (`user_info` -> `info` -> shadow/HW dirty flags), enable state, FIFO thresholds, timings, LCD config, and manual-update framedone callbacks. Global `dss_data` tracks all overlay/manager private state and IRQ registration. Locking is split between `data_lock` (spinlock for shared state) and `apply_lock` (mutex for blocking flows). Key flows: `omap_dss_mgr_apply()`, `dss_mgr_enable_compat()`, `dss_ovl_enable()`, `dss_write_regs()`, `dss_set_go_bits()`, and the ISR `dss_apply_irq_handler()`.

Dependencies: Relies heavily on DSS core helpers (`omap_dss_get_overlay*`, manager/overlay lists), feature queries, and DISPC primitives from `dispc.c` / `dispc-compat.h` such as `dispc_ovl_setup()`, `dispc_mgr_go()`, irq wait helpers, and runtime state queries.

Integration role: This is the bridge between legacy DSS API consumers and modernized lower-level hardware programming. It owns the sequencing that lets users set overlay/manager state asynchronously, then commit safely on VSYNC/FRAMEDONE boundaries.

Risks: Concurrency is the central hazard. Correctness depends on dirty-flag transitions, GO/busy tracking, and ISR-driven shadow clearing. Manual-update and auto-update paths differ materially; manager/overlay detach can fail if pending “extra_info” updates still need hardware propagation. Timeouts often degrade to warnings rather than hard failure, which can hide partially applied state.

Study notes: Start with the comment block describing four cache levels; that mental model explains nearly the entire file. Then trace one overlay change through `set_info` -> `apply` -> `write_regs` -> `GO` -> ISR shadow clear.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/core.c`
Purpose: Top-level OMAP DSS platform driver and subsystem bootstrap/shutdown entry point.

Important symbols/configuration: Global `core` stores the DSS core platform device and default display name. `omapdss_get_default_display_name()`, `omapdss_get_version()`, `dss_get_core_pdev()`, and bus/pad helper wrappers expose board/platform data. Debugfs support is conditionally compiled behind `CONFIG_FB_OMAP2_DSS_DEBUGFS`; `dss_initialize_debugfs()` creates `omapdss/clk`. PM notifier `omap_dss_pm_notif()` suspends/resumes all registered displays. `omap_dss_init()` registers the core platform driver and then calls a config-dependent array of output-driver registration functions.

Dependencies: Platform device/driver APIs, PM notifier framework, debugfs, platform data (`struct omap_dss_board_info`), and subsystem-local output-driver init/uninit functions from other compilation units.

Integration role: Central bootstrap coordinator. It initializes feature tables, debugfs, PM behavior, and then registers the transport/output-specific platform drivers in a defined order.

Risks: This code assumes valid platform data for versioning and optional board callbacks. Initialization rollback depends on the registration/unregistration arrays staying in exact inverse order. Debugfs availability and PM notifier behavior change with config.

Study notes: The `dss_output_drv_reg_funcs` / `dss_output_drv_unreg_funcs` arrays are the architectural summary of transport blocks built into the subsystem.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.c`
Purpose: Compatibility IRQ and output-enable helper layer for DISPC, including ISR registration multiplexing, error handling, and sync wait helpers.

Important symbols/configuration: `DISPC_IRQ_MASK_ERROR` defines the default set of serious hardware faults. `struct omap_dispc_isr_data` and fixed-size `registered_isr[8]` implement an internal ISR fan-out registry. `dispc_compat` also tracks deferred error work and optional IRQ statistics. `omap_dispc_register_isr()` / `omap_dispc_unregister_isr()` manage callbacks; `omap_dispc_irq_handler()` dispatches them and quarantines unhandled error IRQs for `dispc_error_worker()`. Sync helpers include `dispc_mgr_enable_sync()`, `dispc_mgr_disable_sync()`, and `omap_dispc_wait_for_irq_interruptible_timeout()`.

Dependencies: DISPC register accessors from `dispc.c`, DSS feature queries, Linux workqueue/completion/interrupt APIs, and optional debugfs stats hooks.

Integration role: Shields higher layers from raw DISPC IRQ handling. `apply.c` depends on this file for VSYNC/FRAMEDONE waiting and dynamic ISR registration. It also owns recovery actions like disabling underflowing overlays or restarting outputs after sync loss.

Risks: The ISR registry is capped at eight entries. Error handling is intentionally destructive: FIFO underflow disables overlays; sync lost restarts managers with video overlays disabled; OCP errors disable all managers. Callback dispatch copies the ISR table outside the spinlock, which is correct for reentrancy but requires careful reasoning about unregister races.

Study notes: Separate “notification IRQs” from “error IRQs.” The former are multiplexed to clients; the latter are masked, accumulated, and repaired asynchronously.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.h`
Purpose: Public compatibility header exposing a minimal DISPC sync/IRQ helper API.

Important symbols/configuration: Declares `dispc_mgr_enable_sync()`, `dispc_mgr_disable_sync()`, `omap_dispc_wait_for_irq_interruptible_timeout()`, `dss_dispc_initialize_irq()`, and `dss_dispc_uninitialize_irq()`.

Dependencies: Uses `enum omap_channel` and `u32` types from included subsystem/kernel headers.

Integration role: Lets `apply.c` and other DSS code use DISPC IRQ/sync services without depending on the internal implementation details in `dispc-compat.c`.

Risks: Very thin abstraction; behavior is entirely defined by the `.c` file, especially timeout/error semantics.

Study notes: Useful mostly as an API boundary marker. Pair it with `dispc-compat.c` to understand who is expected to own interrupt setup.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.c`
Purpose: Main DISPC hardware driver for register programming, overlay setup, scaling, clocking, runtime PM context save/restore, and component binding.

Important symbols/configuration: `struct dispc_features` captures SoC-specific limits/quirks and scaling algorithms; `dispc_get_features()` selects one by `omapdss_get_version()`. Global `dispc` stores MMIO base, IRQ state, FIFO sizes/assignments, context snapshot, feature table, runtime clocks, and optional `syscon-pol` regmap. Core exported APIs include manager control (`dispc_mgr_*`), overlay setup/control (`dispc_ovl_*`), irq register access, clock/divider helpers, and runtime PM wrappers.

Dependencies: Broadly depends on DSS feature queries, PLL helpers, component framework, runtime PM, regmap/syscon, OF, and the register layout macros in `dispc.h`. Scaling uses coefficient tables from `dispc_coefs.c`.

Integration role: This is the hardware-facing heart of OMAP DSS. Higher layers feed it validated overlay/manager state; it translates that into register programming, timing setup, pixel pipeline scaling, rotation, color conversion, FIFO thresholds, and output enable/disable.

Risks: Very high complexity and hardware coupling. Many paths use `BUG()`/`WARN_ON()` for impossible states, so API misuse can be fatal. Scaling/rotation logic mixes SoC feature gates, format-specific rules, interlace handling, and memory layout math; this is a prime area for subtle regressions. Runtime resume detects lost context indirectly via load-mode reset state, so context assumptions matter.

Study notes: Break study into four parts: feature table selection, manager register programming, overlay setup/scaling math, and runtime PM/context restore. The scaling helpers and rotation offset calculators are the densest logic in the file.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.h`
Purpose: DISPC register map and register-address helper header.

Important symbols/configuration: Defines top-level register offsets (`DISPC_CONTROL`, `DISPC_CONFIG`, etc.), `struct dispc_coef` for FIR coefficients, and a large set of inline helpers translating logical channel/plane IDs into exact register offsets (`DISPC_DEFAULT_COLOR(channel)`, `DISPC_OVL_BA0(plane)`, `DISPC_FIR_COEF_*`, etc.).

Dependencies: Assumes OMAP DSS enums such as `enum omap_channel` and `enum omap_plane` are available. Consumers are primarily `dispc.c` and `dispc_coefs.c`.

Integration role: Encodes ABI-relevant MMIO layout knowledge in a reusable form. This file is the contract between logical DSS concepts and hardware register addresses.

Risks: Inline helpers call `BUG()` on unsupported channel/plane combinations, so callers must already know which registers exist for which block. Register offsets vary materially across plane/channel types, especially LCD2/LCD3 and writeback-related blocks.

Study notes: Treat this as a hardware address atlas. It is most useful while reading `dispc.c`; the inline functions explain why code branches by channel/plane.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc_coefs.c`
Purpose: Static FIR scaling coefficient tables for 3-tap and 5-tap DISPC filtering.

Important symbols/configuration: `coef3_M*` and `coef5_M*` tables define interpolation/downscaling kernels for various scaling factor buckets. `dispc_ovl_get_scale_coef()` maps an increment value (`inc / 128`) into one of those tables; it also special-cases extreme upscaling to avoid visible blockiness by preferring M11/M16/M19 tables.

Dependencies: Uses `struct dispc_coef` from `dispc.h` and is consumed by `dispc.c` scaling code.

Integration role: Data-only companion to the overlay scaling implementation. Hardware filter programming in `dispc.c` is table-driven through this file.

Risks: Behavior is opaque without hardware/filtering context; visual quality issues can stem from table selection even when logic is otherwise correct. The mapping ranges in `dispc_ovl_get_scale_coef()` are discrete, so changes alter image quality rather than basic functionality.

Study notes: This file matters when investigating visual artifacts, not control flow bugs. Pair it with `dispc_ovl_set_scale_coef()` in `dispc.c`.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display-sysfs.c`
Purpose: Sysfs control surface for registered DSS displays.

Important symbols/configuration: Per-display attributes include `name`, `display_name`, `enabled`, `tear_elim`, `timings`, `rotate`, `mirror`, and `wss`. `display_enabled_store()` toggles the panel via driver callbacks after checking connection state. `display_timings_store()` parses either `pal`/`ntsc` or a numeric timing tuple, validates via `check_timings`, then disables, retimes, and reenables the device. The file defines a custom `display_attribute`, `display_sysfs_ops`, and `display_ktype`.

Dependencies: Kobject/sysfs infrastructure, OMAP DSS device/driver callbacks, and optional VENC timing globals for PAL/NTSC parsing.

Integration role: Exposes a generic runtime control plane for all DSS displays, independent of panel-specific sysfs hooks. `display_init_sysfs()` walks all registered displays and creates a kobject per `dssdev->alias` under the DSS core device.

Risks: Attribute availability is callback-dependent; unsupported operations return `-ENOENT`. Timing changes force a disable/enable cycle. There is little policy here, so malformed user interaction can drive hardware reconfiguration directly if the underlying driver allows it.

Study notes: This file is the user-facing entry point into many driver operations. The show/store helpers are thin wrappers over `omap_dss_driver` methods.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display.c`
Purpose: Display registry and common helper layer for OMAP DSS devices.

Important symbols/configuration: Provides default callbacks (`omapdss_default_get_resolution`, `...get_recommended_bpp`, `...get_timings`), global display power management helpers (`dss_suspend_all_devices`, `dss_resume_all_devices`, `dss_disable_all_devices`), and registration/list management (`omapdss_register_display`, `omapdss_unregister_display`, `omap_dss_get_next_device`, `omap_dss_find_device`). `omapdss_register_display()` assigns a `displayN` alias, optionally reads the DT `label`, and fills missing default driver methods. The file also converts between `videomode` and `omap_video_timings`.

Dependencies: Uses the global display list, module/device reference counting, OF alias/label APIs, and DSS driver/device abstractions.

Integration role: Central registry for all display endpoints seen by DSS. Other code uses this list for sysfs creation, suspend/resume walks, and device discovery by graph or policy.

Risks: Registration assumes a consistent DT/non-DT environment and monotonically increments `disp_num_counter` for alias fallback. Suspend/resume helpers trust driver callbacks and only track a boolean `activate_after_resume`, so partial failures are not modeled here.

Study notes: This is the lifecycle glue around `struct omap_dss_device`. Read it early to understand how panel/output drivers become visible to the rest of DSS and to userspace.
