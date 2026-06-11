## `sources/bpf-next/drivers/gpu/drm/panel/panel-khadas-ts050.c`
- Purpose: MIPI-DSI DRM panel driver for two Khadas TS050 variants, selected by DT compatibles `khadas,ts050` and `khadas,ts050v2`.
- Important symbols: `khadas_ts050_panel`, `khadas_ts050_panel_cmd`, and `khadas_ts050_panel_data` abstract a panel instance plus a variant-specific init table; `ts050_init_code` and `ts050v2_init_code` are the core vendor programming payloads.
- Configuration/integration: `khadas_ts050_panel_probe()` hard-codes 4 DSI lanes, `MIPI_DSI_FMT_RGB888`, and video burst/LPM/no-EOT flags; `default_mode` is 1080x1920 at 160 MHz; power comes from regulator `"power"` plus required `"reset"` and `"enable"` GPIOs and optional DT backlight binding.
- Runtime flow: `prepare()` powers rails, toggles GPIOs, emits a few undocumented page-select writes, streams the init table with `mipi_dsi_dcs_write()`, then exits sleep, enables TE, and turns display on; `disable()` and `unprepare()` send display-off / sleep-in and cut power.
- Risks: much of the sequence is explicitly undocumented vendor protocol; some early DCS writes in `prepare()` ignore return values; variant tables are hard to audit manually, and `ts050v2_init_code` includes at least one suspicious size/data pairing (`0xCC` declares size 2 with one explicit byte).
- Study notes: this is a good example of the common Linux DRM “descriptor + init blob” pattern for smartphone-style DSI panels, with almost all hardware knowledge encoded in opaque command arrays.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-kingdisplay-kd097d04.c`
- Purpose: DRM panel driver for the Kingdisplay KD097D04 MIPI-DSI panel.
- Important symbols: `kingdisplay_panel`, `kingdisplay_panel_cmd`, and the flat `init_code[]` table; unlike more structured drivers, every init step is a 2-byte generic write.
- Configuration/integration: `probe()` fixes 4 lanes, RGB888, and video burst/LPM/no-EOT mode flags; `default_mode` is 1536x2048 at 229 MHz; resources are regulator `"power"` and optional `"enable"` GPIO plus backlight from DT.
- Runtime flow: `prepare()` enables power, delays per datasheet timing comments (`T2`, `T4`, `T6`, `T7`), sends the entire vendor init stream with `mipi_dsi_generic_write()`, exits sleep, then turns the display on; `disable()` and `unprepare()` send normal DCS off/sleep commands.
- Risks: the init stream is vendor-supplied and undocumented beyond comments; `enable_gpio` is obtained with `devm_gpiod_get_optional()` but later used unconditionally, so the code relies on GPIO helpers tolerating `NULL`.
- Study notes: compared with Khadas/Leadtek drivers, this one is simpler and shows the “generic write per register pair” style often used when the controller is not DCS-oriented.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk050h3146w.c`
- Purpose: Multi-variant Leadtek 5-inch panel driver supporting `ltk050h3146w`, `ltk050h3146w-a2`, and `ltk050h3148w`.
- Important symbols: `ltk050h3146w_desc` packages per-panel `mode_flags`, `mode`, and an `init()` callback; variant init code exists both as explicit `mipi_dsi_dcs_write_seq_multi()` sequences and as paged command tables (`page1_cmds`, `page3_cmds`, `page4_cmds`) for the A2 revision.
- Configuration/integration: `probe()` selects `panel_desc` from DT match data, gets regulators `"vci"` and `"iovcc"`, optional `"reset"` GPIO, and attaches as a DSI panel with per-variant mode flags; modes are all 720x1280 but with different porch/clock details.
- Runtime flow: `prepare()` enables both supplies, pulses reset, runs the variant init callback through `mipi_dsi_multi_context`, exits sleep, waits 120 ms, and sets display on; `unprepare()` uses `_multi` helpers for display-off/sleep-in and disables both rails.
- Risks: comments already flag uncertainty in vendor data, e.g. repeated page-1 selection and a vendor call to `set_tear_on` “without param”; reset GPIO is optional but then dereferenced without a guard.
- Study notes: this file is useful for comparing three implementation styles inside one driver: hard-coded DCS sequence, paged register-table programming, and descriptor-selected DSI mode configuration.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk500hd1829.c`
- Purpose: Descriptor-driven MIPI-DSI driver for `leadtek,ltk500hd1829` and `leadtek,ltk101b4029w`.
- Important symbols: `ltk500hd1829_desc` selects a `drm_display_mode` plus a flat `init` table of `cmd/data` pairs; `ltk500hd1829_prepare()` replays that table with `mipi_dsi_generic_write()`.
- Configuration/integration: uses regulators `"vcc"` and `"iovcc"`, optional `"reset"` GPIO, external backlight via `drm_panel_of_backlight()`, and fixed 4-lane RGB888 video burst/LPM/no-EOT DSI settings for all variants.
- Runtime flow: `prepare()` enables rails, performs a short reset pulse, writes all init commands, exits sleep, waits 120 ms, and sends display-on; `unprepare()` sends display-off, sleep-in, waits, then disables supplies.
- Risks: vendor init tables are opaque and encode most controller behavior; reset is optional but used unconditionally afterward; per-panel descriptors only vary timing/init table, not link flags, so any future variant needing different DSI transport would require more struct fields.
- Study notes: the file is a smaller, older-style sibling of `panel-leadtek-ltk050h3146w.c`, with less abstraction and no multi-context batching.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lb035q02.c`
- Purpose: SPI-controlled DRM panel driver for the LG.Philips LB035Q02 DPI LCD.
- Important symbols: `lb035q02_write()` builds the 3-byte register-index transfer and 3-byte value transfer in one SPI message; `lb035q02_init()` replays a datasheet-derived register table at probe time.
- Configuration/integration: this is a `spi_driver`, not DSI; runtime panel control is just an `"enable"` GPIO, while display timing is fixed at 320x240 with explicit bus flags for DE/sampling polarity.
- Runtime flow: `probe()` allocates the panel, fetches the enable GPIO, runs full panel initialization immediately, then registers the DRM panel; `enable()` / `disable()` only toggle the GPIO.
- Risks: initialization happens only once at probe, so any panel state loss outside probe/remove paths depends on system-level behavior; the comment in `get_modes()` documents contradictory clock-edge expectations between datasheet and observed hardware.
- Study notes: this is a good contrast case showing a DPI panel whose control plane is SPI-only and whose pixel stream is not managed through the same bus abstraction.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-ld070wx3.c`
- Purpose: Minimal DSI panel driver for the LG LD070WX3-SL01.
- Important symbols: `lg_ld070wx3_prepare()` is the core: bulk-enable `"vdd"`/`"vcc"`, wait 115 ms, soft-reset the panel, then send a few vendor/test-mode writes (`0xae`, `0xee`, `0xef`, `0xf2`) through `mipi_dsi_multi_context`.
- Configuration/integration: fixed mode is 800x1280 at 60 Hz; the driver uses `devm_regulator_bulk_get_const()`, `drm_panel_of_backlight()`, and `devm_mipi_dsi_attach()`. DSI transport is 4 lanes, RGB888, `MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_LPM`.
- Runtime flow: prepare powers and configures the panel; unprepare only enters sleep mode, disables supplies, and enforces a 1 s power-off interval.
- Risks: there is no explicit display-on/display-off command pair, so bring-up relies on the controller’s behavior after soft reset and vendor writes; the 115 ms delay is comment-derived rather than enforced by symbolic timing constants.
- Study notes: the driver is intentionally narrow and shows the “just enough vendor setup around standard DCS sleep handling” pattern.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lg4573.c`
- Purpose: SPI-based DRM panel driver for an LG4573-controlled LCD.
- Important symbols: `lg4573_spi_write_u16()` serializes 16-bit command/data words; display setup is split into `lg4573_display_mode_settings()`, `lg4573_power_settings()`, and `lg4573_gamma_settings()` with hard-coded 16-bit arrays.
- Configuration/integration: this is a `spi_driver` exposing a DPI connector mode of 480x800; there are no regulators, GPIOs, or DT-controlled backlight resources in the visible code.
- Runtime flow: `enable()` calls `lg4573_init()` then `lg4573_power_on()` (`EXIT_SLEEP_MODE` then `SET_DISPLAY_ON`); `disable()` sends display-off then sleep-in; probe only sets up SPI and adds the panel.
- Risks: `lg4573_enable()` ignores the return value from `lg4573_init()`, so initialization failures can be masked by a later successful `display_on`; `struct lg4573` also contains an unused `videomode vm`, suggesting leftover or incomplete refactoring.
- Study notes: unlike the DSI drivers here, this one shows pure SPI transport for what are effectively MIPI DCS-style commands encoded into 16-bit words.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-sw43408.c`
- Purpose: High-end LG SW43408 DSI panel driver for a 1080x2160 panel that only operates with DSC compression enabled.
- Important symbols: `sw43408_panel` carries a `drm_dsc_config`; `sw43408_program()` sends the vendor sequence, packs a PPS with `drm_dsc_pps_payload_pack()`, programs it with `mipi_dsi_picture_parameter_set_multi()`, then enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Configuration/integration: bulk supplies are `"vddi"` and `"vpnl"` with configured load currents; the driver creates its own DCS-backlight device, uses a reset GPIO, marks `prepare_prev_first`, and hard-codes DSI to 4 lanes RGB888 in LPM.
- Runtime flow: `prepare()` enables supplies, performs a reset pulse sequence, runs the programming flow, and powers off on failure; `unprepare()` turns display off, enters sleep, asserts reset, and disables regulators.
- Risks: DSC is not optional here; link/panel configuration depends on careful ordering of LPM, PPS transmission, and compression enable; the vendor sequence is long and opaque, so regressions are likely to be timing/order sensitive.
- Study notes: this file is the most ABI/tooling-relevant of the set because it exercises DRM DSC structures, PPS packing, and DSI compression-mode APIs rather than plain init tables.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lincolntech-lcd197.c`
- Purpose: MIPI-DSI driver for the Lincoln Technologies LCD197 panel.
- Important symbols: `lincoln_lcd197_panel_prepare()` contains the entire vendor initialization sequence inline using `_multi` helpers; separate `enable()`/`disable()` only send display on/off.
- Configuration/integration: fixed 1080x1920 mode, 4 DSI lanes, RGB888, video burst mode; resources are regulator `"power"` plus required `"enable"` and `"reset"` GPIOs and DT backlight.
- Runtime flow: prepare powers the regulator, toggles enable/reset, waits, issues the vendor sequence, sets address mode, exits sleep, and powers down on accumulated error; unprepare sleeps the panel and disables power.
- Risks: the initialization blob is large and undocumented; unlike the Khadas file it is not split into reusable tables, so auditing or diffing revisions is harder.
- Study notes: this driver is structurally close to `panel-khadas-ts050.c`; comparing the two is useful because both target similar 1080x1920 smartphone-style panels but differ in how much variant abstraction they expose.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lvds.c`
- Purpose: Generic LVDS panel driver driven almost entirely by DT timing and bus-format properties.
- Important symbols: `panel_lvds_parse_dt()` pulls orientation, a single `drm_display_mode`, bus flags, panel label, and LVDS `data-mapping`; `panel_lvds_get_modes()` copies those values into the connector and advertises orientation.
- Configuration/integration: platform-driver model, optional `"power"` regulator plus optional `"enable"` and `"reset"` GPIOs, external backlight via `drm_panel_of_backlight()`, LVDS connector type.
- Runtime flow: prepare only enables the regulator and enable GPIO; unprepare reverses that. There is no controller programming because the driver assumes a “dumb” LVDS panel described by DT timing.
- Risks: `reset_gpio` is acquired but never used; the file explicitly warns that complex power sequencing or multiple supplies should use a dedicated driver instead of this generic one.
- Study notes: this is the baseline “data-only panel” implementation in the group; most other files add controller-specific command transport on top of the same DRM panel lifecycle.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lxd-m9189a.c`
- Purpose: Generated MIPI-DSI driver for the LXD M9189A panel using a small EK79007AD3-specific command set.
- Important symbols: the vendor command macros (`EK79007AD3_GAMMA*`, `EK79007AD3_PANEL_CTRL3`), `m9189_reset()`, and `m9189_on()` define the whole bring-up.
- Configuration/integration: resources are a single `"power"` regulator plus required `"reset"` and `"standby"` GPIOs; the fixed mode is 1024x600, 4 lanes, RGB888, video burst.
- Runtime flow: prepare enables the regulator, deasserts standby, performs the reset sequence, and runs `m9189_on()` in LPM; `disable()` enters sleep mode and reasserts standby; `unprepare()` asserts standby/reset and removes power.
- Risks: `disable()` never sends `SET_DISPLAY_OFF`, only sleep-in; the driver mutates `mode_flags` between LPM and non-LPM in different phases, so later command ordering matters.
- Study notes: this is one of the smallest DSI drivers in the set and shows the generated-driver style: a few symbolic command names, hard-coded sleeps, and almost no abstraction.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-magnachip-d53e6ea8966.c`
- Purpose: Hybrid SPI/DBI + DSI panel driver for Magnachip/Samsung AMOLED hardware, with per-panel metadata and backlight behavior.
- Important symbols: `d53e6ea8966_panel_info` abstracts modes, geometry, init callback, and optional backlight registration; `ams495qa01_panel_init()` and `ams495qa01_update_gamma()` are panel-specific logic, with brightness implemented by switching among 16 gamma/ELVSS table entries.
- Configuration/integration: `probe()` initializes a `mipi_dbi` interface on SPI, discovers a DSI host via `drm_of_get_dsi_bus()`, registers a child `mipi_dsi_device`, configures 2-lane RGB888 video burst/LPM/no-EOT mode, and optionally registers a pseudo-backlight.
- Runtime flow: `prepare()` enables `vdd` and optional `elvdd`, toggles enable/reset, and runs the panel init callback; `enable()` exits sleep and turns the display on; `disable()` / `unprepare()` perform the reverse power-down.
- Risks: `reg_elvdd` uses `devm_regulator_get_optional()` but any error is silently converted to `NULL`, which can hide probe-defer or real failures; the split SPI-control/DSI-child topology is more complex than the usual single-bus panel drivers.
- Study notes: this file is valuable for understanding how DRM can glue a DBI control plane to a DSI video path while still presenting one `drm_panel`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-mantix-mlaf057we51.c`
- Purpose: MIPI-DSI panel driver for Mantix MLAF057WE51-X and a YS-branded compatible with slightly different timings.
- Important symbols: `mantix_init_sequence()` is a short generic-write vendor sequence; `default_mode_mantix` and `default_mode_ys` are selected directly from OF match data.
- Configuration/integration: uses three regulators (`"avdd"`, `"avee"`, `"vddi"`), `"reset"` and `"mantix,tp-rstn"` GPIOs, 4-lane RGB888 DSI with video, LPM, burst, and sync-pulse flags; bus format is exposed as RGB888 1x24.
- Runtime flow: `prepare()` powers rails in a specific order with FT8006P timing comments, deasserts both reset lines, and waits; `enable()` sends the vendor sequence, exits sleep, then sets display on; `disable()` / `unprepare()` send off/sleep and reverse the power sequence.
- Risks: the init sequence is undocumented and tiny relative to many other controllers, so a lot of behavior is implicit; `default_mode` comes from match data and is used without a fallback.
- Study notes: this driver is a clean example of separating electrical power sequencing in `prepare()` from logical panel programming in `enable()`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-motorola-mot.c`
- Purpose: MIPI-DSI panel driver for a Motorola-branded 540x960 panel.
- Important symbols: `mot_panel_reset()`, `mot_es2()`, and the `mot_panel_supplies` bulk array define nearly all hardware behavior; `mot_es2()` is the large vendor command block.
- Configuration/integration: 2 DSI lanes, RGB888, `MIPI_DSI_MODE_LPM`; power rails are `"vddio"` and `"vdd"`; there is an optional reset GPIO and DT backlight.
- Runtime flow: `prepare()` bulk-enables supplies, pulses reset, unlocks vendor pages (`0xf0`, `0xf1`), sends the ES2 init sequence, and turns the display on; `disable()` sends display-off and sleep-in; `unprepare()` asserts reset and disables supplies.
- Risks: if initialization fails after regulators are enabled, `prepare()` returns `ctx.accum_err` without explicit cleanup, so failure paths are weaker than in many peer drivers; almost all register semantics are opaque.
- Study notes: the file is straightforward and shows a common “single init function plus fixed mode” pattern with minimal descriptor abstraction.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-nec-nl8048hl11.c`
- Purpose: SPI-driven DRM panel driver for the NEC NL8048HL11 DPI LCD.
- Important symbols: `nl8048_write()` packs 4-byte writes, `nl8048_init()` replays a long register table, and suspend/resume hooks re-enter register 2 low-power mode and fully reinitialize on resume.
- Configuration/integration: uses a single `"reset"` GPIO, SPI mode 0 with 32 bits per word, and a fixed 800x480 DPI mode with explicit bus flags.
- Runtime flow: probe sets up SPI, initializes the panel immediately, and registers it; `enable()` / `disable()` only toggle the reset GPIO; PM resume runs `spi_setup()`, clears register 2, and reruns init.
- Risks: the reset GPIO is effectively used as the panel enable line, so the naming is semantically overloaded; remove calls `drm_panel_unprepare()` even though the panel defines no `prepare`/`unprepare` hooks.
- Study notes: this is another SPI+DPI design, but unlike `panel-lg-lb035q02.c` it includes explicit PM callbacks and a more controller-like register map.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3051d.c`
- Purpose: MIPI-DSI driver for NV3051D-based handheld-console panels, with per-device mode sets and DSI flags selected from DT.
- Important symbols: `nv3051d_panel_info` carries multiple display modes, bus flags, and `mode_flags`; `panel_nv3051d_init_sequence()` is the large undocumented vendor register stream shared across supported compatibles.
- Configuration/integration: compatibles map to different mode tables (`rg351v`, `rg353p`, `rk2023`), including a 120/100/60 Hz trio for RG35x-class devices; the driver uses regulator `"vdd"`, optional reset GPIO, and DT backlight.
- Runtime flow: `prepare()` enables power, pulses reset, runs the init sequence, exits sleep, waits 200 ms, and sets display on; `unprepare()` sends display-off, sleep-in, asserts reset, and disables power; `shutdown()` calls unprepare then disable before detach/remove.
- Risks: `panel_nv3051d_init_sequence()` always returns 0 and never propagates `dsi_ctx.accum_err`, so vendor-command failures can be silently ignored until later DCS commands fail; shutdown/remove ordering is also atypical.
- Study notes: this driver is a good reference for “same controller, different product timing/link policy via panel-info struct” without changing the init blob.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3052c.c`
- Purpose: SPI/DBI DRM panel driver for NV3052C IPS LCD panels, with panel-specific register tables plus a shared common init table.
- Important symbols: `nv3052c_panel_info` packages modes, geometry, bus format/flags, and the per-panel `panel_regs`; `common_init_regs[]` holds gamma and GOA/pad-mapping setup shared by all supported panels.
- Configuration/integration: `probe()` uses `mipi_dbi_spi_init()`, a `"power"` regulator, a required `"reset"` GPIO, and external backlight via DT; connector type is DPI because the pixel stream is parallel even though control is DBI over SPI.
- Runtime flow: `prepare()` enables power, pulses reset, writes panel-specific regs first and common regs second, then exits sleep; `enable()` issues display-on and waits if a backlight exists; `disable()` / `unprepare()` send display-off/sleep-in and power down.
- Risks: all command writes are single-byte register/value transactions, so any controller requirement for grouped/atomic page changes depends entirely on table ordering; there is no extra settle delay between sleep-out and display-on beyond the caller lifecycle.
- Study notes: this file pairs well with `panel-newvision-nv3051d.c`: same vendor family, but one implementation uses DSI command transport and the other uses MIPI DBI over SPI.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35510.c`
- Purpose: Highly configurable MIPI-DSI panel driver for displays built around the Novatek NT35510 controller.
- Important symbols: `nt35510_config` is the key artifact, documenting physical size, DSI mode flags, power-rail voltages, porch/scaler-like timing fields, gamma tables, and optional brightness/CABC control; `nt35510_send_long()` handles long vendor commands by sending a first DCS chunk then trailing generic writes.
- Configuration/integration: the driver supports at least `hydis,hva40wv1` and `frida,frd400b25025`, sets up two supplies (`vdd`, `vddi`), optional reset GPIO, and either external backlight or an internal DCS brightness backlight.
- Runtime flow: `prepare()` powers the panel, reads MTP IDs, switches manufacturer pages, programs page-1 power/gamma state and page-0 display state, exits sleep, optionally configures control-display/CABC, then turns the display on; `unprepare()` performs the reverse.
- Risks: correctness is extremely configuration-sensitive because almost every analog and timing parameter comes from `nt35510_config`; `nt35510_send_long()` assumes the controller accepts a DCS-start + generic-continuation pattern for long payloads, which is controller-specific behavior.
- Study notes: this is the most self-documenting file in the set because the config struct comments encode controller semantics that are hidden as raw tables in most other panel drivers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35560.c`
- Purpose: MIPI-DSI driver for Sony AMOLED panels based on the Novatek NT35560, with support for either command mode or enforced video mode.
- Important symbols: `nt35560_config` provides separate `vid_mode` and `cmd_mode`; `nt35560_set_brightness()` implements a vendor PWM/brightness programming sequence, including CMD2 unlock/page switching.
- Configuration/integration: two Sony compatibles are supported; `probe()` chooses command vs video mode from DT property `enforce-video-mode`, uses one regulator `"vddi"`, optional reset GPIO, hard-coded 2-lane RGB888 DSI, and registers an internal backlight device.
- Runtime flow: `prepare()` powers on, reads panel IDs, enables TE, sends `SET_MDDI` to select DSI, exits sleep, sets display on, and optionally turns on the peripheral in video mode; `unprepare()` performs display-off, sleep-in, waits, then powers off.
- Risks: the timing model for command mode is explicitly approximate; HS/LP rates are hard-coded from vendor experience rather than datasheet proof; brightness programming uses controller-private commands and computed 8-bit divisors from a 10-bit brightness property.
- Study notes: this file is useful for studying how one driver can support both DSI command mode and video mode without changing the physical panel abstraction.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35950.c`
- Purpose: Driver for NT35950-based panels, currently focused on a dual-DSI Sharp LS055D1SX04 design with optional scaling/compression/SRAM output behavior encoded per mode.
- Important symbols: `nt35950_panel_mode` stores the visible `drm_display_mode` plus controller policy bits (`enable_sram`, `is_video_mode`, `compression`, scaler fields, SPR fields); `nt35950_set_cmd2_page()`, `nt35950_set_data_compression()`, and `nt35950_inject_black_image()` are the core controller helpers.
- Configuration/integration: the descriptor says this panel is dual DSI, 4 lanes each; `probe()` looks up a second DSI host from OF graph port 1, registers a secondary DSI device, grabs four regulators (`vddio`, `avdd`, `avee`, `dvdd`), and keeps a connector pointer so runtime mode selection can match the active CRTC mode.
- Runtime flow: `prepare()` enables regulators in a strict order, resets the IC, programs compression/scaler/output state, enables TE, SPR, injects a black image, exits sleep, and sets display on; `unprepare()` turns it off, asserts reset low, and disables all rails.
- Risks: despite generic-looking structs, current logic is effectively specialized to dual-DSI use and touches `dsi[1]` mode flags in `on()`/`off()`; only one mode is currently described and DSC support is still marked TODO.
- Study notes: this is the most complex multi-link driver in the set, and the connector-to-current-mode lookup is the key integration point if more modes or compression states are added later.
