## `sources/bpf-next/drivers/media/i2c/adv7604.c`

Purpose: multi-variant V4L2 subdevice driver for Analog Devices ADV7604/ADV7610/11/12 HDMI/analog video decoders. It handles input routing, timing detection/programming, EDID/HPD, CEC, format negotiation, interrupt handling, and per-register-page I2C access through `regmap`.

Important symbols/configuration:
- `struct adv76xx_state`: runtime state for pads, controls, EDID cache, CEC state, dummy I2C clients, regmaps, selected input, and current DV timings/format.
- `struct adv76xx_chip_info`: variant abstraction layer. It captures page masks, register layout differences, cable-detect/TMDS masks, timing field masks, recommended register scripts, and function pointers such as `set_termination`, `setup_irqs`, `read_hdmi_pixelclock`, `read_cable_det`.
- `adv7604_formats` / `adv7611_formats` / `adv7612_formats`: supported media-bus output encodings per chip.
- `adv76xx_query_dv_timings()` and `adv76xx_s_dv_timings()`: core timing detection/programming path, combining HDMI register reads with STDI-based analog detection and a restart-once fallback.
- `adv76xx_set_edid()`: writes EDID RAM, configures source physical addresses, updates CEC physical address, and delays HPD re-enable via `delayed_work`.
- `adv76xx_cec_*`: optional CEC adapter integration behind `CONFIG_VIDEO_ADV7604_CEC`.

Dependencies and integration role:
- Linux V4L2 subdev framework, DV timings helpers, media pads/events/debugfs, CEC core, GPIO descriptors, `regmap`, I2C dummy/ancillary devices, OF graph parsing, and platform data from `media/i2c/adv7604.h`.
- The driver is a decoder/source entity (`MEDIA_ENT_F_DV_DECODER`) with multiple sink pads and one source pad. It is meant to sit between board wiring and downstream capture hardware, exporting routing, EDID, signal status, timings, and bus-format controls.

Risks:
- Large amounts of magic register programming come directly from vendor recommendations; correctness depends on exact chip variant and input mode.
- `adv76xx_parse_dt()` is explicitly incomplete (`FIXME`) and hardcodes many pdata fields; DT-based deployments get a narrower configuration surface than platform-data users.
- `no_lock_sspd()` has a comment/code mismatch: the comment says chips without AFE should assume lock, but the visible branch returns early when `has_afe` is true. That is worth verifying against hardware behavior.
- ADV7612 support is intentionally narrowed in code (`max_port` and `num_dv_ports` treat it as single-input even though comments note two ports normally exist).
- Several writes require strict ordering/no intervening I2C traffic (`regmap_raw_write` blocks for PLL, gain, offset, EDID), so future refactors must preserve that property.

Study notes:
- Read this as three layers: page access helpers, chip-agnostic decoder logic, then per-variant `adv76xx_chip_info`.
- The cleanest control-flow anchors are `probe()`, `adv76xx_core_init()`, `adv76xx_s_routing()`, `adv76xx_query_dv_timings()`, and `adv76xx_set_edid()`.
- Compared with older decoder drivers, this file modernizes page access via `regmap` and uses async subdev registration plus debugfs infoframe exposure.

## `sources/bpf-next/drivers/media/i2c/adv7842.c`

Purpose: V4L2 subdevice driver for the ADV7842 decoder family, covering HDMI A/B, analog RGB/component, and SDP CVBS/YC paths. It manages multi-page I2C access, DV timings, SD standard detection, EDID/HPD, CEC, free-run/color controls, and a vendor-specific external DDR RAM self-test.

Important symbols/configuration:
- `struct adv7842_state`: central state for mode selection (`ADV7842_MODE_*`), timings, EDID caches for HDMI and VGA, aspect ratio, hotplug work, per-page dummy I2C clients, controls, and CEC state.
- The register-page helpers (`io_*`, `hdmi_*`, `cp_*`, `sdp_*`, etc.) are SMBus-based rather than `regmap`-based.
- `select_input()` is the main hardware mode script dispatcher. It programs very different register sequences for SDP, analog graphics/component, and HDMI.
- `adv7842_query_dv_timings()` / `adv7842_s_dv_timings()` implement timing detection/programming; analog uses STDI heuristics, HDMI reconstructs timings from HDMI-page registers.
- `adv7842_set_edid()` splits EDID management between VGA and HDMI segments and enforces the shared-memory constraint: VGA EDID consumes segment space that can reduce HDMI EDID capacity.
- `adv7842_command_ram_test()` exposes `ADV7842_CMD_RAM_TEST`, resetting the chip, running a BIST-like DDR test, then restoring configuration, EDID, and timings.

Dependencies and integration role:
- Depends on V4L2 subdev/video/pad ops, DV timings helpers, HDMI infoframe parsing, media debugfs, CEC core, and platform data from `media/i2c/adv7842.h`.
- This is a decoder/source entity with several sink selections and one source pad, expected to front a downstream capture pipeline while also handling analog SD and external-memory-assisted SDP features.

Risks:
- The driver is heavily platform-data driven: page addresses, SDRAM characteristics, sync adjustments, input selection, and output bus behavior all come from `adv7842_platform_data`. No DT path is visible here.
- Mode programming is highly script-like, with many vendor-recommended constants and stateful side effects; regressions are easy if register order changes.
- EDID storage for HDMI and VGA shares limited internal memory. The code correctly blocks incompatible combinations, but that constraint is easy to miss when integrating multiple inputs.
- Interrupt handling temporarily disables all device IRQ enables, snapshots/clears several status banks, then re-enables; race behavior around fast mode changes is worth close review.
- Visible probe code initializes the subdevice and internal ops, but unlike newer drivers in this set it does not self-async-register in the shown code. That means registration/activation expectations should be checked in its actual integration path.

Study notes:
- Start with `adv7842_probe()`, `adv7842_core_init()`, `select_input()`, and `adv7842_isr()`.
- The file really contains two drivers in one: CP/HDMI/graphics timing logic and SDP/TV-decoder logic. `adv7842_log_status()` makes that split explicit.
- Compare this file with `adv7604.c`: many concepts are parallel, but this driver predates the `regmap`/chip-info cleanup and exposes more board-memory concerns.

## `sources/bpf-next/drivers/media/i2c/ak7375.c`

Purpose: compact V4L2 lens/VCM driver for Asahi Kasei AK7345 and AK7375 focus actuators. It exposes `V4L2_CID_FOCUS_ABSOLUTE`, powers the actuator through regulators, and ramps lens position during suspend/resume to reduce current draw and mechanical shock.

Important symbols/configuration:
- `struct ak73xx_chipdef`: per-chip register layout and motion policy. It defines position/control registers, shift width, standby behavior, max focus position, movement granularity, and timing delays.
- `ak7345_cdef` vs `ak7375_cdef`: AK7345 uses 9-bit positions and no standby mode; AK7375 uses 12-bit positions and explicit standby.
- `struct ak7375_device`: V4L2 subdev/lens entity plus regulator bulk handles, focus control, and `active` state.
- `ak7375_i2c_write()`: raw write helper for 1- or 2-byte payloads.
- `ak7375_vcm_suspend()` / `ak7375_vcm_resume()`: gradual ramp-down/ramp-up sequences driven by `ctrl_steps`, `ctrl_delay_us`, and `power_delay_us`.

Dependencies and integration role:
- Uses runtime PM, system sleep PM, bulk regulators, V4L2 subdev/control infrastructure, and OF match data for chip selection.
- Integrates as a `MEDIA_ENT_F_LENS` subdevice with no pads, intended to pair with a sensor driver in a camera pipeline.

Risks:
- There is no register readback or device-ID verification; probe trusts `device_get_match_data()` and the board description.
- Focus writes in `ak7375_set_ctrl()` do not explicitly runtime-resume the device; correct behavior depends on the caller holding the subdevice powered when changing focus.
- The resume ramp starts at `focus->val % ctrl_steps`, not at zero or an aligned floor. That makes the first step depend on target modulo and is worth validating against the intended motion profile.
- On resume, a failure after regulators are enabled can return early without immediately unwinding power state in this function; recovery relies on later PM transitions.

Study notes:
- The file is small; the critical logic is almost entirely in `ak73xx_chipdef`, `ak7375_set_ctrl()`, and the suspend/resume callbacks.
- The main distinction from decoder drivers here is that V4L2 is only used as a control surface; there is no media-bus format or timing negotiation.

## `sources/bpf-next/drivers/media/i2c/ak881x.c`

Purpose: simple V4L2 subdevice driver for AK8813/AK8814 TV encoders. It configures analog output standard and interface mode, exposes a fixed YUYV 8-bit interlaced media-bus format, and toggles DAC output streaming.

Important symbols/configuration:
- `struct ak881x`: minimal state with subdevice, platform data pointer, active line count, and device revision.
- Register helpers `reg_read()`, `reg_write()`, `reg_set()` wrap SMBus byte operations.
- `ak881x_s_std_output()`: maps V4L2 TV standards to the encoder’s `VIDEO_PROCESS1` mode nibble and updates `lines` to 480 or 576.
- `ak881x_s_stream()`: turns DACs on/off and switches between composite/component DAC mode based on `pdata->flags & AK881X_COMPONENT`.
- `ak881x_fill_fmt()`: fixed format callback returning `MEDIA_BUS_FMT_YUYV8_2X8`, interlaced field order, SMPTE170M colorspace, and width/height bounded to 720 x current line count.

Dependencies and integration role:
- Depends on SMBus byte-data I2C, platform data from `media/i2c/ak881x.h`, and classic V4L2 subdev core/video/pad ops.
- Serves as a TV-output encoder endpoint. The surrounding bridge/SoC is expected to supply YUYV and choose PAL/NTSC-family output mode.

Risks:
- Very limited feature surface: no SECAM or PAL-N/Nc support, no controls, no events, no runtime PM, and no dynamic input-status reporting.
- Platform data is optional, but without it interface-mode setup is skipped and behavior falls back to hardware defaults.
- The driver uses older subdev style: no media-entity pad initialization beyond pad ops, no TRY/ACTIVE distinction in format handling, and only one hard-coded bus code.
- Detection only checks `DEVICE_ID` values `0x13`/`0x14`; there is no richer capability discovery.

Study notes:
- This file is best understood as a thin register shim rather than a full-featured media component.
- The most meaningful integration points are `ak881x_probe()`, `ak881x_s_std_output()`, and `ak881x_s_stream()`.
