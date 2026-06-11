## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36523.c`
- Purpose: DRM MIPI-DSI panel driver for Novatek NT36523 panels, supporting three panel variants via `panel_desc`: Xiaomi Elish BOE, Xiaomi Elish CSOT, and Lenovo J606F BOE.
- Important symbols/config: `struct panel_info` holds DRM panel state, DSI endpoints, regulator/GPIO/backlight; `struct panel_desc` defines mode tables, DSI parameters, init callback, dual-DSI flag, and whether brightness is driven through DCS. `DSI_NUM_MIN` plus `is_dual_dsi` controls how many DSI devices are attached.
- Dependencies/integration: Uses DRM panel hooks, `mipi_dsi_*_multi()` helpers, OF graph lookup for secondary DSI, regulator `vddio`, reset GPIO, panel orientation from DT, and either `drm_panel_of_backlight()` or an internally created DCS backlight device.
- Risks: The large init sequences are opaque “magic” register scripts with no datasheet backing; dual-DSI registration/attach path is fragile around OF graph correctness; backlight helpers temporarily clear `MIPI_DSI_MODE_LPM`, so concurrent command assumptions matter.
- Study notes: `nt36523_prepare()` powers `vddio`, runs a specific reset pulse train, then variant init; `nt36523_disable()/unprepare()` send display-off/sleep to each DSI link and then assert reset/cut power. `j606f_boe_desc` enables internal DCS backlight, while Elish variants depend on external backlight wiring.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672a.c`
- Purpose: MIPI-DSI panel driver for NT36672A-based Tianma FHD+ phone panels, structured around a panel descriptor with split “on” command tables and an “off” table.
- Important symbols/config: `struct nt36672a_panel_desc` packages one display mode, physical size, DSI bus settings, and command arrays; `nt36672a_panel_cmd` is a strict 2-byte command/value pair; regulator names and enable-load currents are fixed arrays.
- Dependencies/integration: Uses `regulator_bulk_*`, reset GPIO, DSI low-power multi-context helpers, DRM backlight acquisition from DT, and standard `mipi_dsi_attach/detach`.
- Risks: Command transport only supports 2-byte writes, so this driver cannot express longer payload commands without structural changes; reset timing is explicitly stretched to 200 ms because shorter timing caused intermittent white screens, which signals hardware sensitivity.
- Study notes: Prepare sequence is “power on -> first init block -> exit sleep -> display on -> second init block”; unprepare tolerates command failures by clearing `accum_err` before continuing power-down. Only one `compatible` (`tianma,fhd-video`) is visible here.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672e.c`
- Purpose: Single-panel NT36672E DRM driver for a 1080x2408 60 Hz DSI panel with a hard-coded page-switched initialization sequence.
- Important symbols/config: `struct panel_desc` carries mode and init callback; `nt36672e_switch_page()` and `nt36672e_enable_reload_cmds()` abstract the page/reload protocol; regulator set is fixed to `vddi`, `avdd`, `avee`.
- Dependencies/integration: Uses bulk regulators with load hints, reset GPIO, external backlight from DT, and plain DRM panel prepare/unprepare/get_modes hooks.
- Risks: `nt36672e_off()` clears `MIPI_DSI_MODE_LPM` while `nt36672e_on()` sets it, so command-mode assumptions differ between bring-up and shutdown; the init script is vendor-style magic and likely panel-specific despite the generic compatible.
- Study notes: `nt36672e_panel_probe()` loads the descriptor from DT match data and configures DSI lanes/format/flags from it. `prepare_prev_first` is enabled, so bridge/panel sequencing is intentionally ordered before predecessor components.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37700f.c`
- Purpose: Generated DRM driver for a Tianma panel using NT37700F, exposing one 1080x2160@60 mode and a DCS backlight.
- Important symbols/config: `nt37700f_tianma_panel_switch_page()` emits the vendor page-select sequence; panel state is minimal: one regulator named `power`, one reset GPIO, one DSI device.
- Dependencies/integration: DRM panel is initialized manually with `drm_panel_init()`, not `devm_drm_panel_alloc()`. Brightness is read/written with 16-bit DCS large-brightness commands and temporarily disables LPM for transport.
- Risks: Only one power rail is modeled; if hardware needs more rails or delays, this driver depends on board-level abstraction. The command script is short but still opaque vendor programming.
- Study notes: `prepare()` enables supply, toggles reset, runs `nt37700f_tianma_on()`, and leaves reset asserted high on failure. `get_modes()` delegates to `drm_connector_helper_get_modes_fixed()`, so mode handling is intentionally static.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37801.c`
- Purpose: DRM driver for an NT37801/NT37810 AMOLED panel that always operates with DSC compression and internal DCS backlight.
- Important symbols/config: `struct novatek_nt37801` embeds a `drm_dsc_config`; supplies are fixed as `vddio`, `vci`, `vdd`; `novatek_nt37801_switch_page()` wraps the vendor page protocol.
- Dependencies/integration: Relies on `drm_dsc_pps_payload_pack()`, `mipi_dsi_picture_parameter_set()`, and `mipi_dsi_compression_mode()` after panel init. Uses `devm_regulator_bulk_get_const()` and registers its own backlight.
- Risks: DSC is unconditional; any host or panel mismatch would fail at attach or prepare time. The code enables compression only after panel-on commands, so sequencing against host expectations is a key integration point.
- Study notes: `probe()` wires `dsi->dsc` and fills in slice geometry (`slice_width=720`, two slices over 1440px). `prepare()` is the critical path: regulators -> reset -> init script -> PPS transmit -> compression enable -> settle delay.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt39016.c`
- Purpose: SPI-controlled TFT panel driver for NT39016, driving a DPI output panel through register programming over 3-wire SPI.
- Important symbols/config: Register enum and `nt39016_panel_regs[]` define the entire power-on register image; `nt39016_regmap_config` uses 6-bit register addresses plus padding and denies writes to specific ranges via `wr_table`.
- Dependencies/integration: Uses SPI regmap, one `power` regulator, one reset GPIO, DT-supplied backlight, and advertises display bus format/flags to the DRM connector (`MEDIA_BUS_FMT_RGB888_1X24`, sampling edge from panel info).
- Risks: Panel init depends entirely on the correctness of the baked register table; removal path calls `disable` and `unprepare` unconditionally, which assumes the device tolerates redundant shutdown.
- Study notes: `prepare()` powers up, pulses reset, then bulk-writes the register image; `enable()` flips `NT39016_REG_SYSTEM` to release reset/standby and delays 150 ms if a backlight exists. This is a non-DSI panel despite living under `drm/panel`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-olimex-lcd-olinuxino.c`
- Purpose: Generic DRM panel wrapper for Olimex LCD-OLinuXino displays whose timing/metadata are stored in an onboard EEPROM read over I2C.
- Important symbols/config: `lcd_olinuxino_eeprom` is a packed 256-byte layout with magic, revision, panel info, up to four embedded modes, and CRC32 checksum. Mode records are decoded out of the `reserved` area.
- Dependencies/integration: Uses SMBus block reads, CRC32 verification, a `power` regulator, enable GPIO, and DT backlight binding. Connector bus format/flags are populated directly from EEPROM fields.
- Risks: Trust boundary is the EEPROM content; malformed but checksum-valid payloads can still describe odd timings. The code caps `num_modes` to 4 but otherwise treats EEPROM data as authoritative.
- Study notes: `probe()` performs all EEPROM validation before acquiring panel resources. `get_modes()` reconstructs DRM modes field-by-field instead of using a static mode table, making this driver data-driven rather than hard-coded.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-ota5601a.c`
- Purpose: SPI/regmap-driven TFT LCD panel driver for the Orisetech OTA5601A, exporting fixed VGA-like modes over a DPI connector.
- Important symbols/config: `ota5601a_panel_regs[]` is a page-switched vendor init table; `OTA5601A_CTL` is the simple on/off control register; panel metadata lives in `ota5601a_panel_info`.
- Dependencies/integration: Uses 3-wire SPI regmap, a single `power` regulator, reset GPIO, external DT backlight, and publishes bus format/flags from static panel info.
- Risks: Probe takes `panel_info` from `spi_device_id->driver_data`, not OF match data, so DT-only instantiation still depends on a matching SPI modalias path. Init comments note undocumented registers, so portability is low.
- Study notes: `prepare()` powers on, toggles reset, bulk-writes the init table, and waits 120 ms; `enable()/disable()` only flip `OTA5601A_CTL`. Two modes are provided for a `gpt3` panel identifier.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-otm8009a.c`
- Purpose: MIPI-DSI driver for the OTM8009A 480x800 panel, including a DSI-controlled 8-bit backlight path and a long vendor CMD2 init sequence.
- Important symbols/config: Extensive `MCS_*` constants encode address-shifted manufacturer commands; `dcs_write_cmd_at()` writes a low-byte address selector then the high-byte command; `prepared` gates backlight traffic.
- Dependencies/integration: Uses a single `power` regulator, optional reset GPIO, devm backlight registration, DSI video burst/LPM mode, and direct DCS writes for both panel init and brightness updates.
- Risks: Backlight update returns `-ENXIO` before prepare, so callers must tolerate deferred brightness programming. The init sequence mixes documented and explicitly undocumented commands.
- Study notes: `prepare()` powers up, performs reset toggling, then runs `otm8009a_init_sequence()`. `enable()` only enables the backlight; panel-on occurs during prepare, so DRM sequencing matters.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-osd-osd101t2587-53ts.c`
- Purpose: Minimal DSI panel driver for OSD101T2587-53TS, mostly delegating power-state changes to generic DSI peripheral on/off helpers.
- Important symbols/config: `struct osd101t2587_panel` holds one regulator and a pointer to a fixed mode selected from OF match data.
- Dependencies/integration: Uses `mipi_dsi_turn_on_peripheral()` / `mipi_dsi_shutdown_peripheral()`, a single `power` regulator, external backlight from DT, and fixed connector dimensions.
- Risks: No panel-specific command sequence exists here; if hardware ever needs vendor init, this driver is too thin. `enable()` just returns the helper result, so all policy lives in the host/peripheral implementation.
- Study notes: Probe configures 4 lanes, RGB888, video burst + sync pulse + no-EOT. `get_modes()` duplicates the matched mode and sets a hard-coded 217x136 mm size.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-panasonic-vvx10f034n00.c`
- Purpose: DSI panel driver for Panasonic VVX10F034N00 / Novatek NT1397-based 1920x1200 panel with a required minimum power-off interval.
- Important symbols/config: `earliest_wake` stores a real-time timestamp enforcing `MIN_POFF_MS` (500 ms) between unprepare and the next prepare.
- Dependencies/integration: Uses one `power` regulator, DSI peripheral on/off helpers, DT backlight lookup, and a static WUXGA mode.
- Risks: Timing is stateful across power cycles; misuse of system time or out-of-band power control would break the guarantee. There is no reset GPIO, so recovery options are limited to power sequencing.
- Study notes: `prepare()` waits out any remaining minimum-off interval, enables power, waits 250 ms, then sends peripheral-on. `unprepare()` disables power and records the earliest legal wake time.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raspberrypi-touchscreen.c`
- Purpose: Composite driver for the Raspberry Pi 7" touchscreen, combining an I2C-attached ATTINY88 power/PMU, a Toshiba TC358762 DSI-DPI bridge programmed through DSI generic writes, and a DRM panel abstraction.
- Important symbols/config: Large register block defines TC358762 internal registers; the I2C `REG_*` enum addresses the ATTINY MCU; a separate lightweight MIPI-DSI driver (`RPI_DSI_DRIVER_NAME`) is registered just to attach the virtual DSI device.
- Dependencies/integration: I2C side discovers/creates a DSI child via OF graph, then panel prepare/enable use both I2C writes (power, PWM, orientation) and DSI generic bridge register writes. Mode is a single 800x480 timing derived from Pi firmware.
- Risks: `rpi_touchscreen_write()` ignores the return value from `mipi_dsi_generic_write()`, so bridge programming failures are silent. Probe sequencing depends heavily on OF graph correctness and dual-driver registration order.
- Study notes: This is atypical among panel drivers because it is a bridge/power-controller orchestrator, not just a panel IC driver. `prepare()` powers the ATTINY-controlled rails first, then initializes the DSI/PPI/LCD blocks inside the Toshiba bridge.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67191.c`
- Purpose: Raydium RM67191 MIPI-DSI panel driver with vendor MCS script, runtime backlight via DCS, and support for multiple connector bus formats.
- Important symbols/config: `manufacturer_cmd_set[]` is a long table of `cmd,param` pairs sent with generic writes; `color_format_from_dsi_format()` maps DSI format to panel-specific DCS pixel format codes.
- Dependencies/integration: Uses optional reset GPIO, bulk regulators `v3p3` and `v1p8`, explicit backlight device registration, and standard DCS commands for tear mode, pixel format, sleep exit, and display on/off.
- Risks: Backlight paths clear LPM but do not restore it, unlike many other drivers here; that changes subsequent transport mode. `rad_panel_unprepare()` intentionally releases reset again after asserting it to keep the touch controller reachable, which is a non-obvious board-level compromise.
- Study notes: `prepare()` only powers and resets; the real panel programming happens in `enable()`. `video-mode` and `dsi-lanes` are DT-configurable, so bus behavior is less fixed than in most peer drivers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67200.c`
- Purpose: DRM driver for RM67200-equipped DSI panels, with the visible implementation targeting the `wanchanglong,w552793baa` panel via a very large setup callback.
- Important symbols/config: `struct raydium_rm67200_panel_info` carries the full mode, regulator list, and a `panel_setup()` function pointer; `w552793baa_setup()` is the vendor init sequence factored as a callable helper.
- Dependencies/integration: Uses `devm_regulator_bulk_get_const()` from descriptor data, optional reset GPIO, DT backlight, and a static 4-lane RGB888 video-burst DSI configuration.
- Risks: `prepare()` ignores `mctx.accum_err` and always returns 0 after sending init/display-on commands, so command transport failures during bring-up may be lost. Unprepare assumes reset GPIO is present enough to assert high before rail-off, though it is optional.
- Study notes: This file is descriptor-driven like newer panel drivers: probe picks `panel_info` from match data, then generic panel hooks use it. The hard-coded setup table is enormous and likely tied to one exact module.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm68200.c`
- Purpose: RM68200 MIPI-DSI panel driver using explicit manufacturer command pages (`CMD1`/`CMD2 P0..P3`) for power, GOA timing, and gamma setup.
- Important symbols/config: `dcs_write_seq()` and `dcs_write_cmd_seq()` abstract raw DCS buffer writes; the latter exists because some command blocks do not auto-increment addresses. Constants separate command pages and page-specific register meanings.
- Dependencies/integration: Uses a single `power` regulator, optional reset GPIO, DT backlight, and a fixed 2-lane RGB888 video-burst/LPM DSI configuration.
- Risks: Init is write-only and does not track per-command failures beyond ratelimited logging from low-level helpers; the file assumes the panel tolerates that. GOA timing programming is dense and datasheet-light, so maintenance cost is high.
- Study notes: `prepare()` powers, resets, runs `rm68200_init_sequence()`, then exits sleep and sets display on. `unprepare()` performs proper display-off/sleep entry before reset and power removal, unlike some simpler drivers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm692e5.c`
- Purpose: Generated DRM driver for a DSC-only RM692E5 AMOLED panel with 1224x2700@90 Hz mode and DCS backlight support.
- Important symbols/config: `struct rm692e5_panel` embeds `drm_dsc_config`; `rm692e5_on()` is a fixed vendor generic-write script; prepare later sends PPS and enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Dependencies/integration: Uses three regulators (`vddio`, `dvdd`, `vci`), reset GPIO, internal backlight device, and unconditional DSC attachment through `dsi->dsc`.
- Risks: Like other generated smartphone panel drivers, correctness depends on precise sequencing between panel init, PPS transmission, compression enable, and a final refresh-rate register write. The comment notes a missing `slice_per_pkt` handling.
- Study notes: DSC config is single-slice across full width (`slice_width = 1224`), which is notable. After compression is enabled, the driver flips register `0xbd` under page `0xfe=0x40` to select 90 Hz.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm69380.c`
- Purpose: DRM driver for RM69380 panels, including optional dual-DSI registration and a DCS backlight; the visible target is Lenovo J716F EDO.
- Important symbols/config: `struct rm69380_panel` stores two DSI endpoints and two regulators (`vddio`, `avdd`); `rm69380_on()` uses one `mipi_dsi_multi_context` and conditionally toggles LPM on both DSI devices.
- Dependencies/integration: Secondary DSI is discovered through OF graph port 1 and created with `devm_mipi_dsi_device_register_full()`. The panel uses `drm_connector_helper_get_modes_fixed()` for a fixed 2560x1600@90 mode.
- Risks: Only `dsi[0]` is used to send commands in `rm69380_on()/off()`, so secondary-link programming depends on host-side dual-DSI behavior rather than explicit mirrored writes. Probe/removal also rely on devm-managed attach for both links.
- Study notes: `prepare_prev_first` is enabled, and reset timing is relatively long. The driver exposes 11-bit effective brightness (`max_brightness = 2047`) via DCS large-brightness commands.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r61307.c`
- Purpose: DRM driver for Renesas R61307-based 768x1024 DSI panels with optional DT-tunable inversion, contrast, and gamma behavior.
- Important symbols/config: `R61307_MACP` gates manufacturer-command protection; `gamma_setting[][]` contains three predefined 25-byte gamma payloads indexed by `renesas,gamma`; booleans `dig_cont_adj` and `inversion` come from device properties.
- Dependencies/integration: Uses separate `vcc` and `iovcc` regulators, optional reset GPIO, DT backlight, and devm DSI attach.
- Risks: Property-derived `gamma` is not range-checked before indexing `gamma_setting`, so out-of-range DT values would access invalid memory. Panel enable mixes generic writes and DCS writes after sleep exit; ordering sensitivity is high.
- Study notes: `enable()` temporarily disables MACP protection, applies optional contrast/gamma/inversion programming, re-enables MACP, then turns the display on. This is one of the few files here with real feature knobs exposed to DT rather than a fixed vendor script only.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r69328.c`
- Purpose: DRM driver for a JDI/Renesas R69328-based 720x1280 DSI panel with a fixed power and gamma sequence.
- Important symbols/config: Manufacturer protection command `R69328_MACP` wraps access to `R69328_POWER_SET` and three gamma tables `R69328_GAMMA_SET_[ABC]`.
- Dependencies/integration: Uses two regulators (`vdd`, `vddio`), optional reset GPIO, DT backlight, and `devm_mipi_dsi_attach()`. DSI is fixed at 4 lanes, RGB888, video sync pulse, non-continuous clock, LPM.
- Risks: Enable path assumes the static gamma/power payloads are correct for all matched panels; there is no parameterization or readback. Unlike `r61307`, there are no DT knobs to constrain or adapt behavior.
- Study notes: `prepare()` brings up rails in order with 10 ms gaps, resets, then `enable()` sets address mode, pixel format, exits sleep, unlocks MACP, pushes power/gamma tables, re-locks MACP, and turns the display on. The implementation is compact but entirely table-driven.
