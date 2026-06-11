## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7701.c`
- Purpose: DRM panel driver for Sitronix ST7701-based LCDs, supporting both MIPI DSI and SPI/DBI transport with a shared core.
- Important symbols/configuration: `struct st7701_panel_desc` is the main per-panel descriptor: mode, DSI lanes/format, gamma tables, voltage/timing knobs, sleep delay, and optional `gip_sequence()`. `struct st7701` stores transport-specific state plus panel/reset/regulators/orientation.
- Core behavior: `st7701_init_sequence()` computes register values from the advertised `drm_display_mode` (`LNESET`, `PORCTRL`, `INVSEL`) and descriptor voltages/biases, then writes BK0/BK1 command pages. `st7701_switch_cmd_bkx()` handles page switching, and `st7701_vgls_map()` translates discrete negative VGL values into controller codes.
- Dependencies/integration: integrates with DRM panel lifecycle (`prepare/enable/disable/unprepare/get_modes`), DT match data, backlight from `drm_panel_of_backlight()`, regulators, GPIO reset, panel orientation, MIPI DSI attach, or `mipi_dbi_spi_init()` for SPI panels.
- Panel-specific content: most of the file is panel data and opaque vendor GIP command streams (`ts8550b_*`, `rg28xx_*`, etc.), selected by OF compatible strings.
- Risks/study notes: command writes are mostly fire-and-forget via `ST7701_WRITE` and return values are ignored; many GIP sequences are explicitly undocumented vendor BSP copies; `st7701_vgls_map()` silently falls back to `0` on unmatched `vgl_mv`; transport split is clean, but descriptor correctness is critical because timing/voltage fields directly become register programming.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7703.c`
- Purpose: DSI DRM panel driver for Sitronix ST7703-family panels, with several per-device vendor initialization sequences.
- Important symbols/configuration: `struct st7703_panel_desc` carries mode, DSI lane count, mode flags, pixel format, and `init_sequence()`. `struct st7703` adds reset GPIO, `vcc`/`iovcc`, orientation, and a debugfs directory.
- Core behavior: `st7703_prepare()` powers regulators and toggles reset; `st7703_enable()` runs the descriptor init sequence, exits sleep, waits 120 ms, and turns the display on using `mipi_dsi_multi_context` so errors accumulate across long command batches.
- Dependencies/integration: pure MIPI DSI driver with DT match table, backlight hookup through `drm_panel_of_backlight()`, advertised bus format via `drm_display_info_set_bus_formats()`, and optional debugfs support.
- Extra tooling: debugfs `allpixelson` issues `ST7703_CMD_ALL_PIXEL_ON`, waits user-selected seconds, then force-cycles the panel by calling DRM panel disable/unprepare/prepare/enable.
- Risks/study notes: initialization is dominated by large vendor command lists, often noted as panel-vendor supplied or clone-specific; some init sequences already issue sleep-out before `st7703_enable()` does it again, so sequencing depends on controller tolerance; debugfs recovery path is intentionally unsafe outside debugging.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7789v.c`
- Purpose: SPI DRM panel driver for ST7789V panels using 9-bit SPI framing and RGB interface timing setup.
- Important symbols/configuration: `struct st7789_panel_info` parameterizes mode, bus format/flags, inversion mode, and optional partial-mode windowing. `struct st7789v` holds SPI, power regulator, reset GPIO, and orientation.
- Core behavior: `st7789v_prepare()` derives pixel format and signal polarity from DRM mode and bus flags, powers/resets the panel, optionally checks controller ID, then programs porch, power, VCOM, gamma, RAM/RGB control, inversion, and optional partial-row addressing.
- Dependencies/integration: SPI transport with 9-bit words (`spi->bits_per_word = 9`), MIPI DCS command set, backlight via `drm_panel_of_backlight()`, panel orientation, and bus-format advertisement to the connector.
- Notable implementation detail: `st7789v_read_data()` reconstructs controller readback from packed 9-bit SPI responses; `st7789v_check_id()` is skipped if `SPI_NO_RX` is set.
- Risks/study notes: init values are largely hard-coded and shared across variants; partial mode assumes userspace uses the advertised native mode; ID mismatch only warns, so mis-described boards may still initialize; SPI readback bit unpacking is nontrivial and worth reviewing if IDs fail.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-acx565akm.c`
- Purpose: SPI DRM panel driver for Sony ACX565AKM and related MIPI-command-compatible panels, with integrated backlight and CABC sysfs controls.
- Important symbols/configuration: `struct acx565akm_panel` tracks detected panel model/revision, display ID, whether brightness/CABC are supported, guard timing state, and a registered backlight device. Detection uses `MIPI_DCS_GET_DISPLAY_ID` and display status.
- Core behavior: low-level SPI transfers use 9/10-bit command framing in `acx565akm_transfer()`. `acx565akm_power_on/off()` enforce documented sleep timing with `hw_guard_end/hw_guard_wait`, drive reset, exit/enter sleep, set display state, restore CABC, and sync backlight brightness.
- Dependencies/integration: DRM panel enable/disable/get_modes, legacy `backlight_device_register()`, custom sysfs attributes (`cabc_mode`, `cabc_available_modes`), SPI mode 3, GPIO reset.
- Backlight/CABC: brightness is driven with `MIPI_DCS_SET_DISPLAY_BRIGHTNESS` and `MIPI_DCS_WRITE_CONTROL_DISPLAY`; CABC reads/writes `0x55/0x56` and is only exposed if the detected panel supports it.
- Risks/study notes: this driver mixes panel control and backlight policy and still contains TODOs about modern backlight lifecycle; power timing is guarded manually with jiffies rather than runtime PM; detection and feature support are entirely ID-based.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-td4353-jdi.c`
- Purpose: MIPI DSI panel driver for Sony/JDI TD4353 panels used in Xperia devices.
- Important symbols/configuration: `struct sony_td4353_jdi` holds three supplies (`vddio`, `vsp`, `vsn`), separate panel/touch reset GPIOs, and a small `type` enum used to select the mode table. Only `TYPE_TAMA_60HZ` is currently implemented.
- Core behavior: `sony_td4353_jdi_on()` sends a short DCS-only sequence: address ranges, tear-on, pixel format, partial rows, exit sleep, then write-memory-start and display-on. `prepare()` enables regulators, delays, asserts both resets, and runs the on-sequence; `unprepare()` runs the inverse and disables power.
- Dependencies/integration: MIPI DSI only, backlight from DT via `drm_panel_of_backlight()`, `prepare_prev_first = true`, OF match table chooses the panel type.
- Integration role: relatively small “generated then hand-adjusted” driver compared with other panel files; mode calculation is inline in the `drm_display_mode` initializer.
- Risks/study notes: only one panel type exists despite the enum comment suggesting future expansion; reset handling treats touch and panel reset as coupled; there is no explicit `enable/disable`, so the whole panel state change is concentrated in prepare/unprepare.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-tulip-truly-nt35521.c`
- Purpose: DSI DRM panel driver for the Sony Tulip Truly NT35521 panel, with GPIO-controlled backlight plus DCS brightness control.
- Important symbols/configuration: `struct truly_nt35521` carries two supplies (`positive5`, `negative5`), `reset_gpio`, `blen_gpio`, and a DSI-attached backlight. `nt35521_switch_page()` wraps the controller’s page-switch command.
- Core behavior: `truly_nt35521_on()` is a long generated vendor sequence spanning multiple command pages, followed by exit sleep, display on, and a final `0x53` write. `prepare()` enables regulators, runs `truly_nt35521_reset()`, then executes the init sequence; `enable()/disable()` only toggle the backlight GPIO.
- Dependencies/integration: MIPI DSI video mode with several mode flags (`VIDEO_BURST`, `VIDEO_HSE`, `NO_EOT_PACKET`, `CLOCK_NON_CONTINUOUS`), DRM panel backlight object created locally, and standard DSI brightness get/set hooks.
- Backlight model: logical brightness uses DCS brightness commands, but panel visibility is also gated by a dedicated `backlight` GPIO.
- Risks/study notes: reset helper writes the reset GPIO high twice before pulling it low, so the exact pulse semantics are worth validating against hardware intent; the init sequence is almost entirely opaque vendor register programming; enable/disable only affect backlight, while panel sleep/display state lives in prepare/unprepare.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-startek-kd070fhfid015.c`
- Purpose: DSI DRM panel driver for the Startek KD070FHFID015 panel with DCS backlight support and external enable/reset GPIO sequencing.
- Important symbols/configuration: `struct stk_panel` stores the fixed mode, two supplies (`iovcc`, `power`), `enable_gpio`, `reset_gpio`, and a DSI-backed backlight device.
- Core behavior: `stk_panel_prepare()` performs a staged power-up: assert reset low, enable `iovcc`, then `power`, toggle `enable_gpio`, release reset, call `stk_panel_init()` (soft reset, sleep out, interface register programming, brightness, pixel format, address window), then `stk_panel_on()`.
- Dependencies/integration: MIPI DSI video/LPM mode, backlight registered with DCS brightness ops, OF backlight not used because the driver creates its own backlight device.
- Display programming: after generic sleep-out, the driver writes custom registers `DSI_REG_MCAP`, `DSI_REG_IS`, `DSI_REG_IIS`, `DSI_REG_CTRL`, then standard DCS brightness/pixel format/address commands.
- Risks/study notes: power-down path sets `enable_gpio` high after disabling regulators, so GPIO polarity must match board design; prepare path uses individual regulator consumers instead of bulk enable despite storing a bulk array; mode and init sequence are fixed, so variant reuse is limited.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-summit.c`
- Purpose: minimal MIPI DSI panel driver for Apple “Summit”, focused almost entirely on fixed mode advertisement and DCS brightness control.
- Important symbols/configuration: `struct summit_data` just stores DSI, a backlight device, and a DRM panel. `summit_mode` is a fixed non-desktop mode with an unusually narrow `hdisplay` of `60` and tall `vdisplay` of `2008`.
- Core behavior: `summit_get_modes()` marks the connector non-desktop and returns the fixed mode via `drm_connector_helper_get_modes_fixed()`. There is no explicit prepare/enable/disable panel sequence.
- Dependencies/integration: DSI attach, device property `max-brightness`, devm backlight registration, and PM hooks that blank on suspend and restore brightness on resume.
- Integration role: essentially a brightness bridge around a panel assumed to be otherwise self-managed or already initialized.
- Risks/study notes: absence of reset, regulator, or sleep sequencing means this driver relies on platform/firmware state; runtime behavior is almost entirely `mipi_dsi_dcs_set_display_brightness()`; the odd fixed geometry is worth cross-checking when studying consumers.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-r63353.c`
- Purpose: DSI DRM panel driver for Synaptics R63353-based panels, currently only describing Sharp LS068B3SX02.
- Important symbols/configuration: initialization is encoded as small `struct r63353_instr` arrays using `R63353_INSTR(...)`. `struct r63353_desc` supplies the init array, mode, physical size, and a human-readable name.
- Core behavior: `r63353_panel_power_on()` enables `avdd` then `dvdd`, waits large stabilization intervals, and releases reset. `r63353_panel_activate()` soft-resets, oddly sends `ENTER_SLEEP_MODE`, writes the init command list, then exits sleep and turns display on.
- Dependencies/integration: MIPI DSI video mode with `VIDEO_HSE`, `VIDEO_SYNC_PULSE`, `NO_EOT_PACKET`, `LPM`, connector bus format set to `RGB888_1X24`, backlight from DT, and shutdown hook that unprepares the panel.
- Integration role: descriptor-driven, but only one descriptor is present.
- Risks/study notes: the activation sequence’s explicit `ENTER_SLEEP_MODE` before init is unusual and worth comparing against vendor requirements; error handling is clean but initialization flexibility is limited because the descriptor only carries a flat instruction stream.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-tddi.c`
- Purpose: generic-ish Synaptics TDDI DSI panel driver that reads timing from DT and varies only a small set of per-compatible timing delays and lane counts.
- Important symbols/configuration: `struct tddi_panel_data` defines DSI lanes plus sleep/display on/off delays; `struct tddi_ctx` stores a runtime `drm_display_mode` loaded via `of_get_drm_panel_display_mode()`, regulator bulk state, reset/backlight GPIOs, and a backlight device.
- Core behavior: `prepare()` enables three supplies (`vio`, `vsn`, `vsp`), performs a reset pulse train, and sets the backlight GPIO low. `enable()` sends `WRITE_POWER_SAVE`, `WRITE_CONTROL_DISPLAY`, exits sleep, restores DCS brightness from the backlight state, then sets display on.
- Dependencies/integration: DSI video burst/no-HFP mode, fixed-format RGB888, devm regulator bulk lookup with constant supply descriptors, internally registered backlight, and connector mode from DT rather than static tables.
- Backlight behavior: `tddi_update_status()` only writes brightness if `ctx->panel.enabled` is true, relying on DRM panel core state tracking.
- Risks/study notes: there is no vendor-specific init table, so the driver assumes these panels are usable with standard DCS-only sequencing; correctness depends heavily on DT-provided timings and GPIO polarity; backlight GPIO and DCS brightness are both involved, so board wiring matters.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tdo-tl070wsh30.c`
- Purpose: straightforward DSI DRM panel driver for the TDO TL070WSH30 panel.
- Important symbols/configuration: `struct tdo_tl070wsh30_panel` contains one regulator, one reset GPIO, and the DSI link. Mode is fixed at 1024x600.
- Core behavior: `prepare()` enables power, pulses reset high then low, waits 200 ms, exits sleep, waits another 200 ms, then sets display on. `unprepare()` sends display-off, enters sleep, then disables the regulator.
- Dependencies/integration: MIPI DSI video burst + LPM, OF backlight support through `drm_panel_of_backlight()`, and fixed bpc/physical size exported in `get_modes()`.
- Integration role: minimal bring-up driver with very little custom controller programming beyond standard DCS state changes.
- Risks/study notes: no error cleanup on the second DCS failure path beyond regulator disable; no explicit reset reassert on unprepare; all timing is hard-coded and likely controller-sensitive.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td028ttec1.c`
- Purpose: SPI DRM panel driver for the Toppoly TD028TTEC1, programming a JBT controller with 9-bit SPI words.
- Important symbols/configuration: many `JBT_REG_*` definitions model the controller register map; low-level helpers `jbt_ret_write_0`, `jbt_reg_write_1`, and `jbt_reg_write_2` serialize command/data words over SPI.
- Core behavior: `td028ttec1_prepare()` performs a full register init script: wake from deep standby, disable quad mode, enable rails/output, exit sleep, then program display modes, booster/opamp/VCOM/gamma/clock/blanking/asw timing. `enable()/disable()/unprepare()` map to display on/off and sleep/power-down registers.
- Dependencies/integration: SPI mode 3, 9-bit words, OF backlight via `drm_panel_of_backlight()`, fixed 480x640 DRM mode and bus flags.
- Integration role: classic controller-driver style file with almost all behavior expressed as direct register transactions.
- Risks/study notes: initialization uses a shared `ret` accumulator pattern, so later writes are skipped after the first failure; comments explicitly note some bus-edge assumptions may disagree with datasheet and need real-hardware verification.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td043mtea1.c`
- Purpose: SPI DRM panel driver for the TPO TD043MTEA1 with runtime-configurable mirror/mode/gamma via sysfs.
- Important symbols/configuration: `struct td043mtea1_panel` stores current mode bits, 12-entry gamma table, mirror state, and suspend bookkeeping. Register helpers encode 16-bit SPI words with address/data fields.
- Core behavior: `td043mtea1_power_on()` enables the regulator, delays, drops reset, then programs mode, power, mirror, and gamma. `td043mtea1_power_off()` enters standby in two stages and toggles reset. DRM `prepare/unprepare` mostly proxy to those helpers.
- Dependencies/integration: SPI mode 0 with 16-bit words, single `vcc` regulator, reset GPIO, sysfs attribute group (`vmirror`, `mode`, `gamma`), and custom PM suspend/resume that avoids SPI access while the controller is suspended.
- Sysfs role: lets userspace rewrite panel gamma and flipping live by updating registers directly.
- Risks/study notes: PM logic deliberately preserves a logical “powered_on” intent across SPI suspend and reprograms on resume; sysfs writes are largely unchecked beyond simple parsing/range assumptions; there is no locking around live attribute updates.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-tpg110.c`
- Purpose: SPI DRM panel driver for the TPO TPG110 LCD driver chip, which detects the attached panel resolution and exposes the corresponding fixed DRM mode.
- Important symbols/configuration: `struct tpg110_panel_mode` maps controller “magic” resolution values to DRM timings and bus flags; `struct tpg110` stores detected mode plus width/height from DT.
- Core behavior: `tpg110_startup()` deasserts reset, verifies SPI communication using `TPG110_TEST`, reads chip ID and resolution from controller registers, normalizes dual-scan 480x272, selects a matching mode, and forces software control over resolution/standby via `TPG110_CTRL2_RES_PM_CTRL`.
- Dependencies/integration: SPI 3-wire Hi-Z mode, reset GPIO, optional backlight from DT, physical dimensions from DT properties, and enable/disable implemented as standby-bit updates.
- Integration role: unlike most panel drivers, this one is partly a bridge/adapter for a panel-driver IC rather than a known fixed panel model.
- Risks/study notes: width/height are external DT data rather than panel-detected; register access uses unusual 7-bit turnaround handling on reads; the code reads/writes `TPG110_CTRL2_PM` as if it were a register address even though it is defined as a bit, which is a visible point to scrutinize.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-truly-nt35597.c`
- Purpose: dual-DSI DRM panel driver for a Truly NT35597 2K panel, including explicit regulator load management and mirrored command transmission to two DSI devices.
- Important symbols/configuration: `struct nt35597_config` carries the fixed mode and a large `panel_on_cmds` table of opaque vendor commands; `struct truly_nt35597` stores two DSI devices, reset/mode GPIOs, three supplies, and an optional backlight.
- Core behavior: `truly_35597_power_on()` sets regulator loads, bulk-enables power, and performs a reset waveform. `prepare()` enables LPM on both DSIs, broadcasts every vendor command via `truly_dcs_write_buf()`, then exits sleep and turns display on. `unprepare()` sends display off and sleep, then powers down.
- Dependencies/integration: creates/registers a second DSI peripheral by following graph port 1, attaches both endpoints, sets dual-port mode using a GPIO, and registers a DRM panel with optional external backlight.
- Integration role: one of the more complex panel drivers here because it coordinates multiple DSI endpoints and a large generator-derived vendor sequence.
- Risks/study notes: command broadcasting assumes both DSI links remain in lockstep; error handling on multi-DSI attach removes the panel and unregisters the secondary device but does not show more granular unwind; nearly all bring-up policy is embedded in the vendor magic command array.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-g2647fb105.c`
- Purpose: MIPI DSI AMOLED panel driver for Visionox G2647FB105 with internal backlight registration and vendor-specific startup sequence.
- Important symbols/configuration: four regulators are fetched via `devm_regulator_bulk_get_const()`, plus a reset GPIO. Mode is fixed at 1080x2340. Backlight range is exposed as 0..2047 with default brightness 1023.
- Core behavior: `prepare()` bulk-enables supplies, performs a short reset pulse, then runs `visionox_g2647fb105_on()`, which writes several vendor pages/registers, enables TE, sets zero brightness initially, exits sleep, waits 100 ms, and turns display on.
- Dependencies/integration: MIPI DSI video burst + non-continuous clock + LPM, `prepare_prev_first = true`, internal backlight device using `mipi_dsi_dcs_set_display_brightness_large()`.
- Integration role: standard modern DSI panel driver shape with locally owned backlight rather than DT backlight linkage.
- Risks/study notes: `unprepare()` powers down even if `visionox_g2647fb105_off()` fails; reset polarity is active-high in probe but the reset helper drives high then low, so electrical semantics come from board wiring; the init script is entirely opaque vendor programming.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-r66451.c`
- Purpose: DSI DRM panel driver for the Visionox R66451 AMOLED panel, with DSC enabled and DCS backlight control.
- Important symbols/configuration: `struct visionox_r66451` stores two regulators and reset GPIO; probe allocates and attaches a `drm_dsc_config` directly to `dsi->dsc` with slice/count/bpp parameters.
- Core behavior: `prepare()` enables supplies, performs a reset pulse sequence, runs a long vendor init in `visionox_r66451_on()`, then enables DSI compression mode. `enable()` packs and sends DSC PPS, exits sleep, waits 120 ms, then sets display on. `disable()` sends display off and sleep in reverse.
- Dependencies/integration: MIPI DSI with compression, panel-created backlight, fixed mode via `drm_connector_helper_get_modes_fixed()`, and `prepare_prev_first = true`.
- Integration role: split between “analog/controller bring-up” in prepare and “protocol activation” in enable because PPS and display-on happen after DSC is configured.
- Risks/study notes: `visionox_r66451_off()` only clears `MIPI_DSI_MODE_LPM`, so most shutdown behavior is in `disable()` rather than `unprepare()`; physical dimensions are left `0`; DSC configuration is hard-coded in the driver and must stay consistent with the mode and host expectations.
