## `sources/bpf-next/drivers/media/i2c/tc358743.c`
Purpose: V4L2 subdevice driver for the Toshiba TC358743 HDMI-to-CSI-2 bridge. It manages HDMI signal detection, EDID/HPD, CSI transmitter setup, optional CEC, audio status reporting, and bridge registration on I2C.

Important symbols/configuration: `struct tc358743_state` is the central runtime state, carrying platform timing/PLL data, current DV timings, media-bus format, CSI lane count, controls, EDID state, work/timer objects, GPIO reset, and optional `cec_adapter`. The module params `debug` and `packet_type` affect logging and monitored programmable packet type. `tc358743_timings_cap` bounds accepted DV timings. Core hardware programming flows are split across `tc358743_set_ref_clk`, `tc358743_set_pll`, `tc358743_set_csi`, `tc358743_set_csi_color_space`, and `tc358743_initial_setup`.

Dependencies: Uses V4L2 subdev/media-entity/control/event APIs, HDMI infoframe helpers, I2C register access, device tree endpoint parsing, GPIO reset, workqueues/timers, and optional CEC (`CONFIG_VIDEO_TC358743_CEC`). Register semantics are delegated to `tc358743_regs.h` and platform data comes from `<media/i2c/tc358743.h>` or DT parsing.

Integration role: Exposes one source pad producing CSI-2 output, supports EDID get/set, DV timing query/set, media-bus format negotiation (`RGB888_1X24` or `UYVY8_1X16`), and notifies `V4L2_EVENT_SOURCE_CHANGE` on format changes. Probe handles either IRQ-driven or timer-polled interrupt servicing, then registers the subdevice and optional debugfs infoframe readers.

Risks: Register programming is sequencing-sensitive: `enable_stream`, PLL setup, and CSI lane enable/disable depend on correct LP11/HS transitions. Several calculations are approximate or spreadsheet-derived (`fifo_level`, CSI timing fields, lane needs) and comments admit they are not fully generalized. `tc358743_probe` unconditionally calls `cec_register_adapter(state->cec_adap, ...)` even though `state->cec_adap` is only allocated under `CONFIG_VIDEO_TC358743_CEC`; without surrounding guards this is a visible audit point. Concurrency around `CONFCTL` is explicitly protected, implying unguarded writes elsewhere would be dangerous.

Study notes: The driver is organized as a hardware bring-up script plus interrupt-driven state maintenance. Good entry points are `tc358743_probe`, `tc358743_initial_setup`, `tc358743_isr`, and `tc358743_format_change`. The I2C helpers encode 8/16/32-bit register width handling and are reused everywhere, so understanding them clarifies the whole file.

## `sources/bpf-next/drivers/media/i2c/tc358743_regs.h`
Purpose: Register map and bitfield definitions for the TC358743 bridge, covering global control, CSI TX, CEC, HDMI receiver, audio, HDCP, EDID RAM, and infoframe packet regions.

Important symbols/configuration: It defines address constants such as `SYSCTL`, `CONFCTL`, `PLLCTL0/1`, CSI indirect config registers (`CSI_CONFW`, `CSI_CONTROL`, `CSI_ERR_*`), HDMI interrupt/status registers, EDID/HDCP/audio blocks, and packet buffer offsets like `PK_AVI_0HEAD`. Helper macros such as `SET_PLL_PRD`, `SET_PLL_FBD`, `SET_PLL_FRS`, `SET_PHY_AUTO_RST1_US`, `SET_DIV_DLY_MS`, and packet length macros encode chip-specific field formatting.

Dependencies: This header is consumed directly by `tc358743.c`; it has no logic on its own. Its field-width conventions mirror the driver’s split 8/16/32-bit I2C access helpers.

Integration role: It is the ABI boundary between driver logic and silicon register layout. Many driver behaviors rely on these exact masks for interrupt acks, power/reset sequencing, CSI indirect writes, color-space selection, and CEC packet handling.

Risks: The map mixes 8-bit, 16-bit, and 32-bit registers in one namespace, and several comments note registers “Not in REF_01”, meaning some fields are empirically derived or from secondary material. Misusing width-sensitive registers here would silently corrupt accesses because the C driver infers transfer width from call site, not from the header.

Study notes: Read this alongside the helper families in `tc358743.c` (`i2c_rd8/16/32`, `i2c_wr8/16/32`). The most important clusters are `SYSCTL/CONFCTL`, CSI TX control around `0x040C-0x0518`, HDMI interrupt/status around `0x8500+`, and the EDID/infoframe regions.

## `sources/bpf-next/drivers/media/i2c/tc358746.c`
Purpose: V4L2 subdevice driver for the Toshiba TC358746 parallel-input to CSI-2-output bridge. The file explicitly supports only “parallel-in -> CSI-out”.

Important symbols/configuration: `struct tc358746` holds subdev/media state, parsed CSI endpoint config, regmap, refclk/reset/supplies, optional MCLK provider state, PLL settings, and computed MIPI D-PHY timings. `struct tc358746_format` plus `tc358746_formats[]` define supported sink/source media-bus formats and how they map to chip `DATAFMT`/`CONFCTL` fields. Core configuration is split across `tc358746_apply_pll_config`, `tc358746_apply_dphy_config`, `tc358746_apply_misc_config`, `tc358746_enable_csi_lanes`, `tc358746_enable_csi_module`, and `tc358746_enable_parallel_port`.

Dependencies: Uses regmap with big-endian 16-bit/32-bit bulk accesses, V4L2 async notifier/subdev/media-controller APIs, MIPI D-PHY timing helpers, runtime PM, regulators, GPIO reset, clock framework, and device-tree/fwnode endpoint parsing. Unlike `tc358743`, register definitions are local to this file.

Integration role: It bridges a remote parallel source subdevice to a CSI-2 output pad, creates immutable fwnode links to the upstream source, exposes negotiated sink/source formats, reports source CSI bus config, and can optionally publish an output MCLK clock provider. Streaming starts by resuming power, applying PLL/DPHY/misc config, enabling CSI and parallel blocks, then calling upstream `s_stream(1)`.

Risks: Several calculations are heuristic or derived from formulas rather than fixed tables, especially FIFO sizing (`tc358746_calc_vb_size`) and PLL/MCLK searches. `tc358746_apply_misc_config` depends on querying the remote source pad’s link frequency at runtime; missing or invalid upstream reporting will fail streaming. The disable path relies on software reset semantics that preserve registers but reset `START/STRT`, so changes in chip reset behavior would break LP-11 handling.

Study notes: The cleanest way to understand this driver is as three layers: format mapping, clock/PLL derivation, and streaming sequencing. Start with `tc358746_probe`, then `tc358746_init_output_port`, `tc358746_find_pll_settings`, and finally `tc358746_s_stream`.

## `sources/bpf-next/drivers/media/i2c/tda1997x.c`
Purpose: V4L2 HDMI receiver driver for NXP TDA19971/TDA19973. It handles HDMI input detection, timing detection, colorspace conversion, EDID/HPD control, interrupt-driven infoframe/audio updates, and optional ALSA capture codec registration.

Important symbols/configuration: `struct tda1997x_state` carries chip identity, DT/platform configuration, register-page state, detected HDMI/timing/colorimetry/audio state, EDID cache, controls, and delayed HPD work. The static color conversion matrices in `conv_matrix[]` drive CSC programming. `tda1997x_dv_timings_cap` bounds accepted timings. Key setup flows are `tda1997x_setup_format`, `tda1997x_configure_csc`, `tda1997x_configure_vhref`, `tda1997x_configure_vidout`, `tda1997x_configure_audout`, and `tda1997x_core_init`.

Dependencies: Uses V4L2 subdev/control/event APIs, HDMI infoframe parsing, regulators, DT graph parsing, a second I2C dummy client for the CEC/register block, and ALSA SoC component/DAI registration for audio capture constraints. Register layout is externalized in `tda1997x_regs.h`.

Integration role: Exposes a single source pad with bus formats determined by chip type and DT bus width/type, supports DV timings and EDID ops, raises source-change events on input activity or SUS format changes, and optionally exposes an audio codec interface whose rate is constrained from live HDMI infoframe status.

Risks: The driver maintains a paged register model via `tda1997x_setpage`, so page tracking correctness is critical under locking. HDMI activity/timing detection is interrupt-heavy and stateful; wrong interrupt masking or stale `input_detect[]` state can misreport video presence. Audio, CSC, and formatting behavior depend on received AVI/audio infoframes; DVI or malformed HDMI sources fall back to defaults that may not match actual content. There is substantial chip-revision-specific handling (`chip_revision == 0`) that suggests fragile hardware errata workarounds.

Study notes: Follow `tda1997x_probe` to see capability derivation from DT, then `tda1997x_core_init` for hardware initialization, then the IRQ helpers (`tda1997x_irq_*`) to understand runtime behavior. `tda1997x_detect_std` and `tda1997x_parse_infoframe` are the main state extraction routines.

## `sources/bpf-next/drivers/media/i2c/tda1997x_regs.h`
Purpose: Register and bitfield definitions for the TDA1997x HDMI receiver family, including page-based address regions for general control, HDMI packets, extra debug/control, audio, EDID/HPD, NV config, and CEC-side registers.

Important symbols/configuration: Defines the paged register namespace (`REG_*`), timing masks such as `MASK_VPER`, `MASK_HPER`, `MASK_HSWIDTH`, HPD/EDID controls, interrupt top-level and per-block flag/mask bits, audio output format fields, video formatter selectors (`OF_FMT_*`), CSC/VHREF controls, and infoframe buffer base addresses like `AVI_IF`, `SPD_IF`, and `AUD_IF`.

Dependencies: Consumed by `tda1997x.c`. The page model is visible in the address layout and is paired with the driver’s `tda1997x_setpage`/`io_read`/`io_write` helpers.

Integration role: Encodes the hardware ABI needed for timing measurement, interrupt handling, HPD toggling, CSC/formatter setup, audio layout programming, and EDID RAM access. The driver’s runtime decisions are mostly thin wrappers over these constants.

Risks: Because the chip uses page switching, these constants alone are not safe without the page-locking discipline in the driver. The header includes multiple loosely related blocks (video, audio, HDCP, CEC, NV config), so accidental cross-page misuse is easy. Some masks are overloaded status/control fields rather than typed enums, making misuse plausible during maintenance.

Study notes: The most valuable clusters are page `0x00` for runtime state and interrupts, page `0x20/0x21` for EDID/HPD, and page `0x12/0x13/0x14` for HDMI/audio/control tuning. Reading this together with `tda1997x_core_init` makes the initialization sequence much easier to follow.

## `sources/bpf-next/drivers/media/i2c/tda7432.c`
Purpose: Simple V4L2 audio-processor driver for the ST TDA7432, exposing volume, mute, balance, bass, treble, and loudness-related initialization over I2C.

Important symbols/configuration: `struct tda7432` only stores the subdev and clustered controls. Module params `maxvol`, `loudness`, and `debug` affect control ranges and initial programming. Register constants `TDA7432_IN/VL/TN/LF/LR/RF/RR/LD` plus masks such as `TDA7432_LD_ON` and `TDA7432_MUTE` define the hardware command bytes. `tda7432_s_ctrl` maps V4L2 controls to register writes, while `tda7432_set` pushes a default full-device state at probe/remove.

Dependencies: Uses plain I2C transfers and V4L2 control/subdevice APIs. No DT, media pads, or async registration are involved.

Integration role: Acts as an auxiliary audio-processing subdevice in analog capture boards, exposing standard audio controls through V4L2. The driver does not validate chip identity and will operate on any device responding at the same address.

Risks: The file itself admits it will not complain if used with a different device at the same address. Control writes are mostly fire-and-forget; return values from multiple `tda7432_write` calls in `tda7432_s_ctrl` are ignored. The `loudness` module param is global mutable state, so behavior is not per-device.

Study notes: This is a compact example of older V4L2 I2C helper style. The key logic is the encoding in `tda7432_s_ctrl`, especially how balance is implemented through per-channel attenuation rather than a separate balance register.

## `sources/bpf-next/drivers/media/i2c/tda9840.c`
Purpose: Minimal V4L2 tuner-audio helper driver for the SGS Thomson TDA9840 stereo/dual-sound processor with digital identification.

Important symbols/configuration: Register addresses are tiny (`SWITCH`, `LEVEL_ADJUST`, `STEREO_ADJUST`, `TEST`) and output command constants such as `TDA9840_SET_MONO`, `TDA9840_SET_STEREO`, `TDA9840_SET_LANG1`, `TDA9840_SET_LANG2`, and `TDA9840_SET_BOTH` drive mode selection. `tda9840_status` reads a single status byte and interprets bits `0x60` as mono/stereo/bilingual detection.

Dependencies: Uses SMBus byte-data writes, raw one-byte receive for status, and V4L2 subdev tuner ops. No controls, media pads, or async graph integration appear.

Integration role: Provides `s_tuner`/`g_tuner` hooks so a higher-level tuner driver can switch or query audio mode based on detected mono/stereo/bilingual broadcast status.

Risks: Status handling is intentionally simple and treats invalid/failed reads conservatively. Probe does not verify chip identity beyond I2C functionality. The interpretation of `0x60` status values is hard-coded and narrow, so unsupported variants would misreport audio mode.

Study notes: The whole behavior is concentrated in `tda9840_status`, `tda9840_s_tuner`, and `tda9840_g_tuner`. This is a good reference for legacy V4L2 tuner-subdevice integration with almost no framework overhead.

## `sources/bpf-next/drivers/media/i2c/tea6415c.c`
Purpose: Tiny V4L2 routing driver for the SGS Thomson TEA6415C video matrix switch, allowing connections between 8 input pins and 6 output pins.

Important symbols/configuration: The only real operation is `tea6415c_s_routing`, which validates the requested physical pin numbers and encodes them into one command byte per the chip datasheet. The symbolic pin mapping used by clients is defined externally in `tea6415c.h`.

Dependencies: Uses SMBus write-byte support and V4L2 subdev video op `.s_routing`. No state beyond the subdevice is stored.

Integration role: Serves as a board-level matrix switch subdevice inside analog/video capture pipelines where external routing between physical connectors or decoder outputs is needed.

Risks: The API uses chip pin numbers rather than abstract route IDs, so callers must already know the hardware wiring. The validation expression is dense and easy to misread. There is no cached route state or readback capability.

Study notes: This is essentially a thin datasheet encoder. Understanding the byte composition in `tea6415c_s_routing` is sufficient to understand the entire driver.

## `sources/bpf-next/drivers/media/i2c/tea6415c.h`
Purpose: Convenience header defining symbolic constants for TEA6415C “virtual” input/output pin naming so callers do not have to use raw package pin numbers directly.

Important symbols/configuration: `TEA6415C_OUTPUT1..6` map to physical output pins `18,14,16,17,13,15`; `TEA6415C_INPUT1..8` map to physical input pins `5,8,3,20,6,10,1,11`.

Dependencies: Included by `tea6415c.c` and any caller wanting readable route constants.

Integration role: It is the public mini-ABI for the driver’s routing interface, making board code and callers use named endpoints instead of raw pin values.

Risks: The naming comments are easy to misread because the file first says it defines a “virtual pin-order” and then labels the output-pin block before the input-pin block. The constants still expose physical pins underneath, so this is readability aid, not abstraction.

Study notes: Use this header together with the `switch` statements in `tea6415c_s_routing`; the route byte encoding assumes exactly these physical pin assignments.
