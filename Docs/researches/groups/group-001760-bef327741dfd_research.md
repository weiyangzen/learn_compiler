## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83102.c`
- Purpose: DRM MIPI-DSI panel driver for multiple HX83102-based panels, with one shared power/prepare pipeline and per-panel init command tables.
- Important symbols: `struct hx83102` holds regulators/GPIO/orientation/descriptor; `struct hx83102_panel_desc` binds mode, physical size, optional backlight support, and panel-specific `init`; `hx83102_prepare()` sequences `pp1800 -> avdd/avee -> GPIO reset pulse train -> desc->init() -> sleep out/display on`.
- Configuration/data: large per-panel init functions (`starry_*`, `boe_*`, `csot_*`, `ivo_*`, `kingdisplay_*`, `holitech_*`) encode vendor command tables and timing quirks (`msleep(50/60/110)`, bank switching, undocumented registers). `hx83102_of_match[]` maps DT compatibles to descriptors and modes.
- Dependencies: Linux regulator/GPIO/backlight APIs, DRM panel core, MIPI DSI helpers including `mipi_dsi_multi_context`, optional DT backlight/orientation lookup.
- Integration role: generic panel driver reused across several 1200x1920 WUXGA-class panels plus one 720x1600 panel; exposes optional DCS backlight fallback when no external backlight is declared.
- Risks: command tables are opaque and highly panel-specific; changing shared sequencing can break any compatible. Many registers are unnamed (`UNKNOWN_*`), so bring-up/debug depends on downstream/vendor knowledge. Error unwinding is careful but only around power-up path.
- Study notes: common pattern is “shared transport/power + descriptor-driven init blob”. `prepare_prev_first = true` matters for bridge ordering. Backlight writes temporarily clear `MIPI_DSI_MODE_LPM`, unlike most init traffic.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112a.c`
- Purpose: single-panel HX83112A DRM MIPI-DSI driver generated from vendor DT settings.
- Important symbols: `struct hx83112a_panel` stores DSI device, bulk supplies (`vdd1`, `vsn`, `vsp`), and reset GPIO. `hx83112a_on()` is the full initialization sequence; `hx83112a_reset()` performs a 0-1-0 reset pulse pattern.
- Configuration/data: one fixed `hx83112a_mode` at 1080x2340@60; `hx83112a_of_match[]` matches `djn,9a-3r063-1102b`.
- Dependencies: regulator bulk API, GPIO, DRM panel core, DSI multi-write helpers, `drm_connector_helper_get_modes_fixed()`.
- Integration role: minimal fixed-function panel driver that expects a DT backlight and attaches as a 4-lane RGB888 video-burst/HSE/non-continuous-clock DSI panel.
- Risks: init sequence is monolithic and opaque; no descriptor layer for reuse. `hx83112a_disable()` toggles off/sleep but leaves backlight policy to the external backlight device. No orientation handling.
- Study notes: unlike `hx83102`, this driver performs sleep-out/display-on inside the init helper itself, so `prepare()` is effectively “power + reset + full panel-on”.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112b.c`
- Purpose: DRM MIPI-DSI driver for one HX83112B-based panel with built-in DCS backlight creation.
- Important symbols: `struct hx83112b_panel`, static `hx83112b_supplies[]` (`iovcc`, `vsn`, `vsp`), `hx83112b_on()`/`hx83112b_off()`, `hx83112b_bl_update_status()` for DCS brightness updates.
- Configuration/data: fixed 1080x2160 mode; DT compatible `djn,98-03057-6598b-i`. Probe uses `devm_regulator_bulk_get_const()` and always creates a DCS backlight with 12-bit range.
- Dependencies: regulator bulk API, backlight core, DRM panel, MIPI DSI/DCS helpers.
- Integration role: self-contained panel node that does not rely on `drm_panel_of_backlight()`, instead exposing brightness over DCS `set_display_brightness_large()`.
- Risks: no explicit `.disable` panel op; power-off happens in `unprepare()` via `hx83112b_off()`. Backlight update clears `MIPI_DSI_MODE_LPM`, but init path does not explicitly manage LPM beyond default mode flags. Command stream is mostly undocumented.
- Study notes: good example of mixing fixed timing, DCS tear-on/brightness setup, and a software-created backlight device.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83121a.c`
- Purpose: multi-panel HX83121A driver supporting optional DSC and dual-DSI topologies.
- Important symbols: `struct himax` holds up to two DSI devices, `panel_desc`, DSC config, bulk supplies, reset/backlight; `panel_desc` separates DSC/non-DSC modes and init sequences; module param `enable_dsc` globally selects DSC path.
- Configuration/data: two descriptors (`boe_ppc357db1_4_desc`, `csot_ppc357db1_4_desc`) share timings and DSC config but differ in init tables. `ppc357db1_4_dsc_cfg` defines DSC 1.1, 800-pixel slice width, 8bpc, 8bpp.
- Dependencies: DRM panel core, DRM DSC helpers (`drm_dsc_pps_payload_pack`, `mipi_dsi_picture_parameter_set_multi`), regulator bulk, DT graph for secondary DSI discovery, optional DCS backlight creation.
- Integration role: more advanced panel abstraction than the other drivers here; it can register a secondary DSI peripheral from graph port 1, attach both links, and switch between compressed and uncompressed mode tables at runtime via module parameter.
- Risks: `enable_dsc` is global, not per-panel/DT, so behavior changes module-wide. `ctx->dsc = *desc->dsc_cfg` assumes every descriptor provides DSC config. `prepare()` enables the backlight, but `unprepare()` does not explicitly disable it. Dual-DSI host discovery/registration is a probe-time failure point.
- Study notes: `to_primary_dsi()` intentionally uses DSI1 for sync on dual-DSI panels. Mode selection in `get_modes()` depends on the module parameter, so ABI-visible connector modes change with module load option.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx8394.c`
- Purpose: shared HX8394/HX8399-family DRM MIPI-DSI panel driver with per-panel init sequences and one mode per panel.
- Important symbols: `struct hx8394`, `struct hx8394_panel_desc`, panel-specific init functions (`hsd060bhw4_init_sequence`, `powkiddy_x55_init_sequence`, `mchp_ac40t08a_init_sequence`, `hl055fhav028c_init_sequence`), and standard panel ops `prepare/enable/disable/unprepare`.
- Configuration/data: descriptors define DSI lane count, mode flags, pixel format, and init callback. Compatible table covers HannStar, Huiling, Powkiddy, and Microchip panels.
- Dependencies: regulators `vcc`/`iovcc`, optional reset GPIO, panel orientation from DT, DRM panel and DSI helpers.
- Integration role: base model for simpler descriptor-driven DSI panel drivers; `enable()` runs init sequence then exits sleep and turns display on, while `prepare()` only powers rails and deasserts reset.
- Risks: support spans both HX8394 and HX8399 command sets under one file, so register naming is only partially accurate. Some init data uses undocumented commands. Failure handling in `enable()` attempts sleep-in recovery, but state remains largely panel-defined.
- Study notes: this file is the explicit ancestor for `panel-himax-hx83102.c`; the pattern is “probe wires desc -> enable runs desc->init_sequence”. Orientation is surfaced through `.get_orientation`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-hydis-hv101hd1.c`
- Purpose: minimal DRM MIPI-DSI driver for the Hydis HV101HD1 panel.
- Important symbols: `struct hv101hd1` with DSI pointer and two bulk supplies; `hv101hd1_prepare()` just enables regulators and issues `EXIT_SLEEP_MODE`/`SET_DISPLAY_ON`; `hv101hd1_disable()` performs the inverse DCS sequence.
- Configuration/data: one fixed 1366x768 mode, compatible `hydis,hv101hd1`, two supplies `vdd` and `vio`, 2 DSI lanes, RGB888, video + LPM mode.
- Dependencies: regulator bulk helpers, DRM panel core, DSI DCS helpers, DT backlight lookup.
- Integration role: straightforward fixed-mode panel binding with no reset GPIO and no vendor-specific init table.
- Risks: no error checking of `mipi_dsi_multi_context.accum_err` in prepare/disable, so DCS failures are effectively ignored. No orientation support.
- Study notes: this is the simplest pattern in the set: power rails plus generic DCS sleep/display commands only.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9322.c`
- Purpose: SPI/regmap-based DRM panel driver for ILI9322 controllers that can front several distinct input buses and internally scale some modes down to a 320x240 TFT.
- Important symbols: `struct ili9322_config` is the per-system ABI surface (panel size, signal polarities, input mode, voltage tuning, gamma arrays); `struct ili9322` stores computed register values; regmap bus hooks implement 8-bit register/value SPI transfers with bit 7 as read/write selector.
- Configuration/data: multiple predefined DRM modes correspond to serial RGB, parallel RGB, YUV, and BT.656 input modes. OF match includes a fully described `dlink,dir-685-panel` config and a generic `ilitek,ili9322` entry with `NULL` data.
- Dependencies: SPI, regmap, three regulators (`vcc`, `iovcc`, `vci`), optional reset GPIO, videomode/DRM panel core.
- Integration role: acts more like a bridge/configurator than a pure glass description: the exported connector mode reflects the incoming video stream the controller accepts, not necessarily the physical pixel matrix.
- Risks: visible bug in probe defaulting: when `vcom_amplitude_percent` is absent, the code writes `ili->vcom_high = U8_MAX` instead of `ili->vcom_amplitude = U8_MAX`. Generic `ilitek,ili9322` match has `NULL` config, but probe rejects missing configuration. Several validation/error messages have minor formatting/wording issues only.
- Study notes: good example of system-specific configuration baked into `of_match` data instead of panel-specific init blobs. Gamma is packed from separate positive/negative nybbles into eight hardware registers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9341.c`
- Purpose: SPI + MIPI-DBI based driver for ILI9341 panels used in DPI/RGB mode, with one concrete board configuration (`st,sf-tc240t-9370-t`).
- Important symbols: `struct ili9341_config` is a large register image for board-specific initialization; `ili9341_dpi_init()` emits the whole setup over MIPI DBI; `ili9341_dpi_*` panel ops handle regulator/reset power sequencing and mode reporting.
- Configuration/data: `ili9341_stm32f429_disco_data` defines timings, power/VCOM/gamma/interface bytes, RGB polarity, address windows, and pixel format. Probe requires optional `reset` and `dc` GPIOs and uses `mipi_dbi_spi_init()`.
- Dependencies: backlight header is included but not used in visible code; actual dependencies are SPI, MIPI DBI, regulator bulk API, DRM panel core, DT/spi match tables.
- Integration role: board-specific panel driver exposing a DPI connector while using SPI only for panel control/command transport.
- Risks: configuration is highly static and cast away from `const` in `ili9341_dpi_init()` for no visible reason. No external/backlight hookup. The file header mentions “dbi+dpi part”, but only the DPI/panel half is visible here.
- Study notes: this file is essentially “register-script-as-struct” rather than “register-script-as-callback”. Bus polarity bits are translated into DRM bus flags and sync flags in `get_modes()`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9805.c`
- Purpose: MIPI-DSI panel driver for ILI9805 panels with descriptor-driven instruction arrays.
- Important symbols: `struct ili9805_instr` stores an arbitrary DCS write buffer plus optional delay; `ILI9805_INSTR()` macro builds static command entries; `struct ili9805_desc` binds init script, mode, and physical size.
- Configuration/data: two descriptors (`gpm1780a0_desc`, `tm041xdhg01_desc`) each provide a fixed timing and a long init script. Probe hardcodes 2 DSI lanes and a video-sync-pulse/LPM/non-continuous/no-EOT transport setup.
- Dependencies: regulators `dvdd`/`avdd`, reset GPIO, DRM panel core, MIPI DSI DCS helpers, DT backlight lookup.
- Integration role: typical table-driven panel driver where activation iterates `desc->init[]`, then sends generic sleep-out/display-on. Descriptor sizes are separate from mode structs rather than copied into the mode.
- Risks: `activate()` uses raw `mipi_dsi_dcs_write_buffer()` for all script entries, so command semantics are opaque to helpers. `unprepare()` ignores return from `ili9805_deactivate()`. Physical dimensions live in `desc`, but `get_modes()` populates connector sizes from the duplicated mode; if mode width/height are unset, descriptor size is unused in visible code.
- Study notes: this is a clean example of converting vendor init tables into data instead of handwritten per-panel init functions.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.c`
- Purpose: shared core for ILI9806E transports, factoring out regulator/reset/backlight/panel registration from DSI and SPI frontends.
- Important symbols: `struct ili9806e` stores opaque `transport`, embedded `drm_panel`, up to two supplies, and reset GPIO. Exported helpers: `ili9806e_get_transport()`, `ili9806e_power_on()`, `ili9806e_power_off()`, `ili9806e_probe()`, `ili9806e_remove()`.
- Configuration/data: `ili9806e_probe()` conditionally adds a second supply `vccio` and sets `prepare_prev_first` only for specific compatibles (`densitron,dmt028vghmcmi-1d`, `ortustech,com35h3p70ulc`).
- Dependencies: regulator bulk API, GPIO, DRM panel core, DT backlight lookup, exported symbols for modular reuse.
- Integration role: transport-neutral glue layer letting DSI and SPI drivers share the same power/reset/backlight conventions while keeping their own mode/init logic.
- Risks: compatible-based behavior is embedded in the core, so adding new panels may require editing shared code rather than only frontend descriptors. Supply array is fixed at 2 entries, matching current logic but constraining future expansion.
- Study notes: this file is intentionally small and ABI-like; its main contract is “frontend owns transport/modes/init, core owns power and panel registration”.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.h`
- Purpose: public internal header exposing the ILI9806E core API to the DSI and SPI frontend drivers.
- Important symbols: transport accessor `ili9806e_get_transport()`, power helpers, probe/remove helpers.
- Dependencies: relies on forward visibility of `struct drm_panel` and `struct device` from includers.
- Integration role: thin boundary between `panel-ilitek-ili9806e-core.c` and transport-specific implementations.
- Risks: no struct definitions are exposed, so all state sharing must go through `void *transport` and the helper functions.
- Study notes: the header intentionally keeps the core opaque; frontend drivers store their own descriptor/state and recover it through `ili9806e_get_transport()`.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-dsi.c`
- Purpose: MIPI-DSI frontend for ILI9806E panels built on the shared core.
- Important symbols: `struct ili9806e_dsi_panel_desc` describes fixed mode, DSI bus configuration, and optional init callback; `struct ili9806e_dsi_panel` stores DSI handle, descriptor, and orientation; `ili9806e_dsi_prepare()/unprepare()` delegate power to the core and transport init/off locally.
- Configuration/data: two panel descriptors (`com35h3p70ulc_desc`, `dmt028vghmcmi_1d_desc`) with full init sequences and fixed timings; probe fetches orientation from DT and registers the panel through `ili9806e_probe()`.
- Dependencies: MIPI DSI helpers, DRM fixed-mode helper, panel orientation DT helper, shared ILI9806E core.
- Integration role: transport-specific half that converts panel descriptors into DSI lane/format/mode_flags programming and wraps core power management around DCS init/on/off.
- Risks: `ili9806e_dsi_unprepare()` ignores return from `ili9806e_dsi_off()` and returns only power-off status. Remove path calls `mipi_dsi_detach()` without logging failures. Init scripts are long raw page/register sequences.
- Study notes: unlike some other panel drivers, this one uses the shared core for backlight hookup and `prepare_prev_first` policy, so probe logic is thinner than standalone DSI drivers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-spi.c`
- Purpose: SPI/MIPI-DBI frontend for ILI9806E panels, again reusing the shared core.
- Important symbols: `struct ili9806e_spi_panel_desc` carries mode, bus format/flags, and SPI init callback; `struct ili9806e_spi_panel` stores SPI device, `mipi_dbi`, and descriptor; `rk050hr345_ct106a_init()` programs the panel over DBI commands.
- Configuration/data: one descriptor `rk050hr345_ct106a_desc` with 480x854 timing, RGB888 1x24 bus format, and DE/posedge bus flags. Probe initializes DBI transport with `mipi_dbi_spi_init()` and then delegates panel registration to `ili9806e_probe()`.
- Dependencies: SPI, MIPI DBI, DRM panel core, media bus format definitions, shared ILI9806E core.
- Integration role: exposes the panel as a DPI connector while using SPI only for command transport, mirroring the architectural split also seen in `ili9341`.
- Risks: `ili9806e_spi_prepare()` does not send generic sleep-out/display-on itself; it depends entirely on the descriptor init sequence to do whatever the panel needs. `unprepare()` always returns 0 unless power-off logging is needed, so panel-off command failures are swallowed.
- Study notes: compared with the DSI frontend, this file adds connector bus-format metadata in `get_modes()`, which is essential for downstream RGB interface wiring.
