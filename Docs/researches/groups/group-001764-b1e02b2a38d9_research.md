## `sources/bpf-next/drivers/gpu/drm/panel/panel-ronbo-rb070d30.c`
- Purpose: minimal DRM `drm_panel` driver for Ronbo RB070D30 MIPI-DSI video panel. Lifecycle is simple: enable `vcc-lcd`, toggle `power`/`reset` GPIOs in `prepare()`, use DCS sleep exit/enter in `enable()/disable()`, and publish one fixed 1024x600 mode.
- Important symbols/config: `struct rb070d30_panel` holds DSI device, one regulator, and four GPIOs (`power`, `reset`, `updn`, `shlr`); `default_mode`; `rb070d30_panel_dsi_probe()` configures `MIPI_DSI_MODE_VIDEO | _BURST | _LPM`, `RGB888`, 4 lanes, plus optional DT backlight hookup.
- Dependencies/integration/risks: integrates via OF compatible `ronbo,rb070d30` and `module_mipi_dsi_driver()`. `updn`/`shlr` are forced low only once, implying board wiring matters. No panel ID/readback, no init command table, and no error recovery around `regulator_disable()`/GPIO failures, so this is timing- and board-assumption-heavy.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams581vf01.c`
- Purpose: Samsung AMS581VF01 AMOLED DSI panel driver with integrated DCS backlight control. `prepare()` enables four rails, pulses reset, sends a short manufacturer init sequence, then exposes a fixed 1080x2340 mode.
- Important symbols/config: `ams581vf01_on()`/`off()` use `mipi_dsi_multi_context` and MCS unlock/lock commands around vendor writes (`MCS_PASSWD`, `MCS_ACCESS_PROT_OFF`); backlight path is `ams581vf01_bl_update_status()` using `mipi_dsi_dcs_set_display_brightness_large()` after temporarily clearing `MIPI_DSI_MODE_LPM`; probe sets 4 lanes, `RGB888`, `VIDEO_BURST`, non-continuous clock, and `prepare_prev_first = true`.
- Dependencies/integration/risks: depends on bulk regulators `vdd3p3`, `vddio`, `vsn`, `vsp`, a mandatory reset GPIO, and `drm_connector_helper_get_modes_fixed()`. Brightness writes mutate `dsi->mode_flags` in place, so concurrent users would need care. The mode is labeled “cmd mode” in the module description but configured as video burst mode, so studying intended host/panel behavior is worthwhile.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams639rq08.c`
- Purpose: Samsung AMS639RQ08 AMOLED DSI panel driver with a larger vendor init sequence and DCS backlight read/write support. Power-up is regulator bulk enable, reset pulse, complex MCS programming, then fixed 1080x2340 mode exposure.
- Important symbols/config: `ams639rq08_on()` is the core, with multiple password domains (`MCS_PASSWD1/2`), protected register windows, page address programming, FFC/OFC-like tuning, error-flag configuration, and brightness initialization. Backlight supports both `update_status` and `get_brightness`, again toggling out of LPM for transactions.
- Dependencies/integration/risks: integrates as OF `samsung,ams639rq08`, 4-lane RGB888 video-burst DSI with non-continuous clock. Like the previous driver, correctness depends almost entirely on opaque magic constants and strict timing. `get_brightness()` returning `u16` as `int` is fine, but state consistency depends on the panel actually honoring DCS brightness reads.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-atna33xc20.c`
- Purpose: eDP panel driver for Samsung ATNA33XC20 where the panel cannot use `panel-simple` because it needs strict runtime-PM-managed power sequencing, HPD handling, and delayed EL_ON3 control.
- Important symbols/config: `struct atana33xc20_panel` tracks regulator, AUX, HPD GPIO/flags, cached EDID, and multiple `ktime_t` timestamps; `atana33xc20_suspend()/resume()` implement T12/HPD timing; `enable()/disable()` control `el_on3_gpio` with the documented “must power-cycle before next enable” rule; `get_modes()` runtime-resumes and reads EDID over DP AUX/DDC.
- Dependencies/integration/risks: integrates through `drm_dp_aux_bus`, `dp_aux_ep_driver`, runtime PM, optional GPIO HPD or controller HPD callback, and optional DP AUX backlight registration. Main risk is sequencing fragility: the code enforces several vendor timing notes, and violating disable→unprepare→prepare→enable ordering can leave backlight dead. Error handling around `pm_runtime_get_sync()` in `get_modes()` is light, so PM failures could leak odd states.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-db7430.c`
- Purpose: SPI/MIPI-DBI-driven Samsung DB7430 DPI panel driver for a 480x800 RGB display. It powers regulators, resets the controller, sends a large fixed register script, then uses DPI timings for video output while SPI only handles control.
- Important symbols/config: `struct db7430` contains `mipi_dbi`, `drm_panel`, reset GPIO, and two regulators; `db7430_power_on()` writes address mode twice, then a long init covering panel driving, source/gate control, timing, gamma, bias, DCDC, and VCL; `enable()` performs sleep exit, NVM load, CABC-related setup, then display on.
- Dependencies/integration/risks: depends on SPI transport via `mipi_dbi_spi_init()`, DT backlight via `drm_panel_of_backlight()`, and fixed media bus format `RGB888_1X24` with negative-edge pixel sampling. Many registers are labeled unknown, so maintainability depends on reverse-engineered behavior. There is no readback/ID validation, and backlight fallback is still a FIXME.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ld9040.c`
- Purpose: SPI-connected AMOLED panel driver with software-managed gamma/backlight selection rather than standard DCS brightness. It parses timing/dimensions from DT, powers rails, resets, sends a fixed init script, and maps brightness levels to precomputed gamma tables.
- Important symbols/config: `ld9040_gammas` is the key data asset; `ld9040_dcs_write()` emits 9-bit SPI words where the high bit distinguishes command/data; `ld9040_brightness_set()` writes one gamma table then `MCS_GAMMA_CTRL`; `ld9040_parse_dt()` reads `power-on-delay`, `reset-delay`, and videomode metadata.
- Dependencies/integration/risks: integrates as SPI+DPI with `videomode`, two regulators (`vdd3`, `vci`), a reset GPIO, and a raw backlight device using non-linear scale. Error propagation is centralized through `ctx->error`, which is simple but easy to misuse if future code forgets to clear it. Brightness changes write directly over SPI regardless of panel power state, so callers depend on higher-level panel/backlight sequencing being sane.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ltl106hl02.c`
- Purpose: straightforward fixed-mode Samsung 10.6" DSI panel driver: enable one regulator, optional reset pulse, issue sleep exit/display on, and expose one 1920x1080 mode.
- Important symbols/config: `samsung_ltl106hl02_prepare()` uses `mipi_dsi_multi_context`; optional `reset_gpio`; fixed mode in `samsung_ltl106hl02_mode`; probe configures 4 lanes, RGB888, `MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_LPM`, and optional DT backlight via `drm_panel_of_backlight()`.
- Dependencies/integration/risks: small integration surface through OF compatible `samsung,ltl106hl02-001` and `devm_mipi_dsi_attach()`. No vendor init sequence, ID read, or regulator bulk handling, so it assumes the panel works with standard DCS only. If the optional reset GPIO is absent, power sequencing relies entirely on supply and DCS timing.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d16d0.c`
- Purpose: compact command-mode MIPI-DSI AMOLED panel driver for 864x480. It only does reset, TE enable, sleep exit, display on/off, and fixed mode publication.
- Important symbols/config: `struct s6d16d0` holds a single regulator and optional reset GPIO; probe sets explicit `hs_rate`/`lp_rate`, 2 lanes, RGB888, and `MIPI_DSI_CLOCK_NON_CONTINUOUS`; `prepare()` enables `vdd1`, pulses reset, enables TE at VBLANK, then exits sleep.
- Dependencies/integration/risks: integration is light, with OF compatible `samsung,s6d16d0` and ordinary `mipi_dsi_attach()`. Since there is no controller-specific init table, correctness depends on panel ROM defaults. Error unwinding is partial: failures after regulator enable do not disable the supply before returning.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d27a1.c`
- Purpose: SPI/MIPI-DBI control driver for a Samsung S6D27A1 480x800 DPI RGB panel. It powers two rails, resets, exits sleep, unlocks “level 2” control, writes a long resolution/power/source/panel script, then turns display on.
- Important symbols/config: `s6d27a1_dbi_read_commands` exposes MTP ID reads; `s6d27a1_read_mtp_id()` logs three ID bytes; init is centered in `s6d27a1_power_on()` with named MCS commands like `RESCTL`, `MANPWR`, `PWRCTL1`, `SRCCTL`, and `PANELCTL`; mode setup also programs DPI bus flags and bus format.
- Dependencies/integration/risks: SPI-only control with `mipi_dbi_spi_init()`, DT backlight via `drm_panel_of_backlight()`, and no detach-time power-down beyond panel removal. The driver trusts a large opaque init sequence and uses ID reads only for logging, not validation, so mis-bound hardware could still be driven.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d7aa0.c`
- Purpose: multi-variant Samsung S6D7AA0 DSI controller driver covering at least LSL080AL02, LSL080AL03, and LTL101AT01. The descriptor table selects mode, mode flags, whether DSI backlight fallback exists, password behavior, and init/off callbacks.
- Important symbols/config: `struct s6d7aa0_panel_desc` is the central abstraction; `s6d7aa0_lock()` handles vendor key sequences with optional third password register; variant init functions encode panel-specific register scripts; probe applies per-variant mode flags on top of video burst DSI and optionally creates a DCS backlight if no external backlight is found.
- Dependencies/integration/risks: integrates via OF match `.data`, bulk regulators `power`/`vmipi`, reset GPIO, `drm_panel_of_backlight()`, and fallback `devm_backlight_device_register()`. `s6d7aa0_prepare()` enables regulators but on init failure only asserts reset, not regulator disable, which looks like a leak/cleanup gap. Variant logic is extensible, but a wrong descriptor binding would silently program the wrong panel.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fa7.c`
- Purpose: generated-style Samsung S6E3FA7 DSI panel driver with reset-only power control and DCS backlight. It resets, exits sleep, enables TE, writes a short vendor register block, and exposes one 1080x2220 mode.
- Important symbols/config: `s6e3fa7_panel_on()` uses `mipi_dsi_multi_context` and a locked vendor write to `0xf4`; backlight functions use `mipi_dsi_dcs_set/get_display_brightness_large()`; probe configures 4-lane RGB888 video burst with non-continuous clock and LPM, plus an always-created raw backlight.
- Dependencies/integration/risks: no regulators are modeled, so the driver assumes rails are handled elsewhere. `unprepare()` only asserts reset, while `disable()` sends display-off/sleep-in. That split is fine if the panel core calls both in order, but it means reset-only cleanup on some failure paths.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fc2x01.c`
- Purpose: Samsung S6E3FC2X01 AMOLED DSI driver with extensive vendor bring-up, explicit multi-level test-key handling, and DCS brightness control. It represents a modern phone-class 1080x2340 panel with three supplies.
- Important symbols/config: macros `s6e3fc2x01_test_key_on/off_lvl{1,2,3}` encode protected register domains; `s6e3fc2x01_on()` is a dense vendor sequence touching TE, CASET/PASET, ELVSS, sync parameters, power-save, and panel tuning; probe uses bulk regulators `vddio/vci/poc`, 4-lane RGB888 video burst with non-continuous clock + LPM, and a platform-style backlight with 0..1023 range.
- Dependencies/integration/risks: integrates as OF `samsung,s6e3fc2x01-ams641rw`, but the matched `.data` mode pointer is currently unused. Comments and mode configuration suggest UX-centric behavior (“keep the display on for flicker-free experience”), but there is no extra policy layer here. Like similar drivers, `mode_flags` are mutated during brightness I/O, and correctness depends on undocumented magic sequences.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c`
- Purpose: full-featured AMOLED DSI driver with vendor gamma/VINT tables, custom backlight device, and per-panel-type differences (`HA2_TYPE` vs `HF2_TYPE`). It implements more of Samsung’s brightness pipeline than the simpler fixed-gamma drivers.
- Important symbols/config: large static `gamma_tbl` and `vint_table`; helper write macros and command helpers like `test_key_on_f0/fc`, `freq_calibration()`, `aor_control()`, `caps_elvss_set()`, `hbm_off()`; `s6e3ha2_set_brightness()` recomputes gamma and VINT from brightness 0..100; probe sets regulators `vdd3/vci`, reset+enable GPIOs, and custom backlight registration.
- Dependencies/integration/risks: integrates through OF match data selecting mode and panel type, 4-lane non-continuous/no-EOT DSI, and `prepare_prev_first`. The driver directly manipulates backlight `props.power` to reflect panel state, so callers must respect panel ordering. Huge static vendor tables are the main study surface; the code is structured, but the hardware meaning of many writes remains opaque.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha8.c`
- Purpose: Samsung S6E3HA8 DSI panel driver for a DSC-only WQHD panel. It combines regulator/reset sequencing, vendor init, DSC configuration, PPS packet emission, and fixed 1440x2960 mode publication.
- Important symbols/config: `struct s6e3ha8` embeds `drm_dsc_config`; `s6e3ha8_amb577px01_wqhd_on()` enables compression, sets scaler/OMOK parameters, CASET/PASET, FFC, and default gamma/AID/VINT values; probe unconditionally assigns `dsi->dsc = &priv->dsc` and fills DSC 1.1 parameters (`slice_width=720`, `slice_height=40`, 8bpc, 8bpp with 4 fractional bits).
- Dependencies/integration/risks: integrates via `drm_dsc_pps_payload_pack()` and `mipi_dsi_picture_parameter_set_multi()`, so host-side DSC support is mandatory. No backlight object exists here. The prepare sequence sends PPS after vendor init and before enable; that ordering is a key study point for other DSC panel bring-up.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63j0x03.c`
- Purpose: small AMOLED DSI driver for a 320x320 panel, with vendor gamma tables mapped onto a raw backlight device. It powers rails, initializes panel state, then separately enables display and brightness-related control.
- Important symbols/config: `gamma_tbl[NUM_GAMMA_STEPS][GAMMA_CMD_CNT]`, `s6e63j0x03_get_brightness_index()`, and `s6e63j0x03_update_gamma()` define brightness behavior; `panel_init()` unlocks level 2 and MTP access, sets porch/frame timing, CASET/PASET with `FIRST_COLUMN`, LTPS timing, TE edge, and exits sleep; probe uses 1-lane RGB888 DSI with reduced horizontal blanking flags.
- Dependencies/integration/risks: custom backlight is separate from standard DCS brightness and only updates the gamma/MTP command set. The fixed `FIRST_COLUMN` offset is panel-specific and easy to miss when studying display addressing. Error handling is straightforward but not defensive against partial init progress after some DCS writes.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-dsi.c`
- Purpose: DSI transport adapter for the shared `s6e63m0` core. It provides 1-byte DCS reads and chunked DCS writes over MIPI DSI, then delegates all panel logic to `s6e63m0_probe()`/`remove()`.
- Important symbols/config: `s6e63m0_dsi_dcs_write()` is the important transport quirk: writes more than 15 data bytes by resending the command with `MCS_GLOBAL_PARAM` offsets; probe configures 2-lane RGB888 DSI with explicit HS/LP rates and video burst mode.
- Dependencies/integration/risks: tightly coupled to `panel-samsung-s6e63m0.[ch]`. The chunking logic is transport-specific and likely mirrors controller limits; it is the main ABI-relevant detail here. If the underlying panel command format changes, the global-parameter continuation behavior is the first place to audit.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-spi.c`
- Purpose: SPI/MIPI-DBI transport adapter for the shared `s6e63m0` core. It allocates a `mipi_dbi`, registers custom read commands, and passes SPI-specific read/write callbacks into the common probe path.
- Important symbols/config: `s6e63m0_dbi_read_commands` lists readable MCS IDs; `s6e63m0_spi_dcs_write()` uses `mipi_dbi_command_stackbuf()` then delays ~300us; probe calls `mipi_dbi_spi_init()` before the shared `s6e63m0_probe()`.
- Dependencies/integration/risks: the split cleanly isolates transport from panel policy. Since the common core owns panel state and backlight, this file is only transport glue. Study note: compare this with the DSI adapter to understand which constraints are in the panel logic versus the bus layer.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0.c`
- Purpose: common panel implementation for Samsung S6E63M0, shared by DSI and SPI transports. It owns power sequencing, panel detection, gamma/ACL/ELVSS brightness policy, panel init, DRM mode publication, and backlight registration.
- Important symbols/config: large static datasets `s6e63m0_gamma_22`, `s6e63m0_acl`, `s6e63m0_acl_per_gamma`, `s6e63m0_elvss_offsets`, `s6e63m0_elvss_per_gamma`; transport abstraction via function pointers `dcs_read`/`dcs_write`; `s6e63m0_check_lcd_type()` reads ID bytes and derives `elvss_pulse`; exported `s6e63m0_probe()`/`remove()` let multiple bus frontends reuse the core.
- Dependencies/integration/risks: depends on the header-defined MCS constants, two regulators, reset GPIO, and a transport capable of the shared callbacks. Brightness updates write ELVSS, ACL, gamma, then trigger gamma apply, so backlight is really a multi-parameter analog tuning pipeline. Error accumulation in `ctx->error` simplifies call sites but hides which write failed unless logs are preserved.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0.h`
- Purpose: shared interface/header for the S6E63M0 transport split. It centralizes MCS command numbers and declares the exported common probe/remove functions.
- Important symbols/config: constants like `MCS_ELVSS_ON`, `MCS_TEMP_SWIRE`, `MCS_LEVEL_2_KEY`, `MCS_MTP_KEY`, `MCS_PGAMMACTL`; prototypes for `s6e63m0_probe()` and `s6e63m0_remove()`, with transport callback signatures exposing read/write abstraction.
- Dependencies/integration/risks: this is the ABI boundary between the core panel logic and DSI/SPI adapters. If command IDs or callback contracts change, both transport frontends must stay in sync.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams427ap24.c`
- Purpose: Samsung AMS427AP24 panel driver with S6E88A0 controller, implementing detailed brightness-to-candela mapping using AID, ELVSS, and gamma tables rather than plain DCS brightness.
- Important symbols/config: large assets `s6e88a0_ams427ap24_br_to_cd`, `aid`, `elvss`, and `gamma`; `set_brightness()` maps 0..255 brightness to a candela enum, derives vendor payloads (`b2`, `b6`, `ca`), unlocks level-1 commands, pushes AID/ACL/ELVSS/gamma, then triggers update via `0xf7`; optional `flip-horizontal` device property affects init via register `0xcb`.
- Dependencies/integration/risks: integrates through 2-lane RGB888 DSI, two regulators, reset GPIO, and a raw backlight device. The brightness mapping logic is dense but explicit; it is the key study area. Because initialization calls `set_brightness()` during panel-on, backlight table correctness is required even for boot/default display bring-up.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams452ef01.c`
- Purpose: simpler S6E88A0-based AMOLED DSI panel driver for AMS452EF01 with fixed default gamma/AOR/ELVSS setup and no dynamic backlight object.
- Important symbols/config: `s6e88a0_ams452ef01_on()` unlocks level-2 commands, sets pixel clock divider polarity, exits sleep, writes one fixed gamma blob to `0xca`, fixed AOR to `0xb2`, ELVSS to `0xb6`, disables ACL, triggers `0xf7`, then display on; probe uses 2-lane RGB888 video burst DSI.
- Dependencies/integration/risks: relies on two regulators `vdd3`/`vci` and a reset GPIO, but does not expose brightness control to userspace or other subsystems. That makes it simpler but less featureful than the AMS427AP24 driver. If runtime brightness control is needed later, the fixed initialization constants are the obvious extension point.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e8aa0.c`
- Purpose: full Samsung S6E8AA0 AMOLED DSI panel driver with variant-aware gamma tables, panel ID/version probing, DT-provided timings, orientation-dependent panel condition programming, and software brightness selection across 25 gamma levels.
- Important symbols/config: `struct s6e8aa0_variant` maps panel version to gamma tables; three large gamma table families (`v32`, `v96`, `v142`) plus helper routines for panel condition, source/pentile/power/ELVSS control; `s6e8aa0_read_mtp_id()` reads `0xd1` after setting return packet size and chooses a variant; DT parsing pulls delays, dimensions, and `flip-horizontal`/`flip-vertical`.
- Dependencies/integration/risks: integrates through 4-lane RGB888 video-burst DSI with auto-vertical mode, two regulators, reset GPIO, and a fixed-brightness panel policy internal to the driver rather than a backlight device. The study focus is the version split and how panel orientation feeds into low-level control bytes in `panel_cond_set_v142()`. Risks are mostly around opaque vendor tables and the fact that panel version mismatches are fatal.
