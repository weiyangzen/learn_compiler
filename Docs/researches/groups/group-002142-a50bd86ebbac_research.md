## `sources/bpf-next/drivers/media/i2c/og0ve1b.c`
- Purpose: V4L2 I2C subdevice driver for the OmniVision `og0ve1b` sensor, exposing a single `640x480` monochrome `MEDIA_BUS_FMT_Y8_1X8` mode at 120 fps with runtime PM and CCI/regmap access.
- Important symbols/config: fixed `OG0VE1B_LINK_FREQ_500MHZ`, `OG0VE1B_MCLK_FREQ_24MHZ`, chip ID `0xc75645`, one hardcoded mode table `og0ve1b_640x480_120fps_mode`, and controls for `VBLANK`, exposure, analogue gain, and a 1-bit test-pattern toggle via `pre_isp`.
- Dependencies: Linux clock/regulator/GPIO/runtime-PM APIs, V4L2 subdev/control/fwnode helpers, and CCI helpers (`cci_read`, `cci_write`, `cci_multi_reg_write`) over I2C.
- Integration role: probe validates DT endpoint link frequency, gets regulators/clock/reset GPIO, powers up to read chip ID and `pre_isp`, initializes media entity + subdev state, then uses `enable_streams`/`disable_streams` for the V4L2 streaming path.
- Risks: pixel-rate is computed as `link_freq / bpp` and hardware config does not validate CSI-2 lane count, so timing metadata may be wrong if the sensor is not effectively treated as a 1-lane source. The driver is also single-mode only, so all format negotiation collapses to that one table.
- Study notes: the control path is conventional for modern sensor drivers: `VBLANK` dynamically shrinks/grows exposure range, controls are only pushed when runtime-PM says the device is active, and stream-on does reset -> mode table -> control replay -> mode-select.

## `sources/bpf-next/drivers/media/i2c/os05b10.c`
- Purpose: V4L2 driver for the `os05b10` 5 MP Bayer sensor, exposing one `2592x1944` 10-bit `SBGGR` mode over 4-lane CSI-2.
- Important symbols/config: `OS05B10_XCLK_FREQ` is fixed at 24 MHz, chip ID is `0x530641`, the main programming payload is `os05b10_common_regs[]`, and `supported_modes_10bit[]` defines one mode with `vts=2006`, `hts=1744`, `bpp=10`.
- Dependencies: CCI/regmap register access, V4L2 subdev/state/control APIs, fwnode endpoint parsing, regulators/GPIO/clock/runtime-PM.
- Integration role: endpoint parsing enforces exactly 4 data lanes and a 600 MHz link frequency; probe then powers the sensor, identifies it, creates controls, registers a media entity/subdev, and streaming writes the common register list before replaying user controls.
- Risks: `os05b10_set_pad_format()` never explicitly sets `fmt->format.code`, so the stored active format depends on prior state instead of being force-normalized to `MEDIA_BUS_FMT_SBGGR10_1X10`. `os05b10_disable_streams()` logs stream-off failure but always returns `0`, hiding hardware write errors from callers.
- Study notes: this file is a straightforward “single static mode” sensor driver; the notable extra is `get_selection()`, which advertises both native array size and active crop bounds/defaults.

## `sources/bpf-next/drivers/media/i2c/ov01a10.c`
- Purpose: ACPI-oriented V4L2 sensor driver for `ov01a10` and `ov01a1b`, with crop/selection support, flip-aware Bayer handling, analogue/digital gain, and test patterns.
- Important symbols/config: native array `1296x816`, default output `1280x800`, one link frequency (`400 MHz`), one data lane, and per-variant `ov01a10_sensor_cfg` tables controlling bus format, crop alignment, border handling, and flip-offset quirks.
- Dependencies: CCI/regmap plus raw `regmap_multi_reg_write`, V4L2 stateful pad-selection APIs, ACPI match data, regulators/GPIO/clock/runtime-PM.
- Integration role: probe gets variant config from ACPI, validates CSI-2 endpoint + lane count, powers the device, identifies the chip, installs controls, and registers a sensor subdev. Streaming pushes PLL settings, global settings, the active crop/format-derived mode registers, then user controls.
- Risks: `V4L2_CID_HFLIP` and `V4L2_CID_VFLIP` paths call helper writers but ignore their return values, so flip programming failures are silently lost. The file also intentionally preserves an old userspace Bayer-order quirk for `ov01a10`, which is correct for compatibility but important if studying “true” raw ordering.
- Study notes: this is the richest file in the set for crop/flip interactions. The key design is that flip is not just a bit toggle: it may shift crop-window registers by 1 pixel/line to preserve Bayer layout and ABI compatibility.

## `sources/bpf-next/drivers/media/i2c/ov02a10.c`
- Purpose: MediaTek-era V4L2 driver for `ov02a10`, exposing a single `1600x1200` raw Bayer mode over 1 CSI-2 lane using SMBus byte transactions rather than CCI/regmap.
- Important symbols/config: chip ID register `0x02` with expected ID `0x2509`, one mode table `ov02a10_1600x1200_regs[]`, optional DT properties `rotation` and `ovti,mipi-clock-voltage`, and controls for exposure/gain/vblank/test pattern.
- Dependencies: classic I2C SMBus helpers, V4L2 subdev/control APIs, mutex-based serialization, runtime-PM, GPIO/clock/regulator APIs, DT/fwnode parsing.
- Integration role: probe validates endpoint link frequencies, sets Bayer code according to `rotation`, initializes controls/entity, and registers a subdev; stream-on replays the static mode table, then control values, optional orientation, optional TX-speed override, and finally writes the stream bit.
- Risks: `ov02a10_check_hwcfg()` drops the endpoint handle with `fwnode_handle_put(ep)` and then still reads `ovti,mipi-clock-voltage` from `ep`, which is a lifetime bug. Probe also resets `mipi_clock_voltage` to the default after `check_hwcfg()`, so any parsed DT override is overwritten.
- Study notes: control writes all go through “page select -> register write -> global effective” sequences, which is a common older OmniVision pattern. Unlike the CCI-based drivers, this file manually serializes almost everything with its own mutex.

## `sources/bpf-next/drivers/media/i2c/ov02c10.c`
- Purpose: V4L2 CCI/regmap driver for `ov02c10`, supporting one `1928x1092` 10-bit mode with either 1 or 2 CSI-2 lanes and explicit lane-specific register tables.
- Important symbols/config: chip ID `0x5602`, fixed link frequency `400 MHz`, `supported_modes[]` with lane-dependent default frame timing, lane-specific sequences in `lane_settings[]`, and controls for analogue gain, digital gain, exposure, blanking, flips, and test pattern.
- Dependencies: CCI helpers, regmap multi-write, V4L2 pad/state/control APIs, ACPI and OF matching, runtime-PM, regulators/clock/reset GPIO.
- Integration role: probe checks endpoint lane count and frequency support, powers on and identifies the sensor, builds controls, registers a media entity/subdev, and streaming writes the common mode sequence plus a lane-specific sequence before replaying controls.
- Risks: this driver assumes one static frame size and uses lane count to scale default `vts`; that keeps nominal FPS aligned, but lane count materially changes timing semantics and is easy to misread when studying control defaults. Also, flip controls alter window/rotate registers but the exported media-bus code remains fixed, so Bayer-order implications are implicit.
- Study notes: compared with `ov02a10`, this is the cleaner modernized version of the same class of driver: stateful pad ops, CCI access, and runtime-PM integrated directly into stream enable/disable paths.

## `sources/bpf-next/drivers/media/i2c/ov02e10.c`
- Purpose: V4L2 CCI/regmap driver for the `ov02e10`, exposing one `1928x1088` 10-bit 2-lane mode with paged register banks and “command hold/update” semantics.
- Important symbols/config: chip ID `0x45025610`, fixed 2-lane 360 MHz link, one mode table `mode_1928x1088_30fps_2lane[]`, and control write sequencing using `OV02E10_REG_COMMAND_UPDATE` plus page switches.
- Dependencies: CCI/regmap with 8-bit address mode, V4L2 subdev/state/control helpers, ACPI/OF matching, runtime-PM, regulators/clock/reset GPIO.
- Integration role: probe validates endpoint config, powers the device, reads chip ID from page 0, initializes controls for the default mode, registers a sensor subdev, and stream-on pushes the mode table then replays user controls before toggling stream mode registers.
- Risks: initial `HBLANK` control setup uses `mode->hts - mode->width`, but the file later recomputes HBLANK via `to_pixels_per_line() - width`; with `hts=534` and `width=1928`, the initial control value is likely nonsensical until `set_format()` runs. That makes the control initialization path worth double-checking.
- Study notes: the interesting pattern here is transactional control programming: write `COMMAND_HOLD`, switch to the relevant page, touch one or more control registers, then write `COMMAND_UPDATE`.

## `sources/bpf-next/drivers/media/i2c/ov08d10.c`
- Purpose: V4L2 SMBus-based driver for `ov08d10`, supporting three 2-lane modes (`3280x2460`, `3264x2448`, `1632x1224`) and two supported external clock rates (`19.2 MHz` and `24 MHz`).
- Important symbols/config: the `ov08d10_lane_cfg` structure bundles per-link-frequency PLL tables and the supported modes; Bayer media-bus code is derived dynamically from `hflip`/`vflip`; streaming uses a page-0 soft-reset sequence before writing PLL and mode tables.
- Dependencies: SMBus byte ops, reset-controller API, runtime-PM, mutex serialization, V4L2 subdev/control APIs, ACPI/OF matching.
- Integration role: probe finds a matching clock rate index, derives lane configuration from endpoint data, powers on and identifies the sensor, initializes controls for the default mode, then registers the sensor subdev. Stream-on chooses a PLL table based on both mode and input clock.
- Risks: `ov08d10_get_hwcfg()` logs `ov08d10->cur_mode->data_lanes` before `cur_mode` is initialized, which is a clear null/uninitialized dereference bug. `ov08d10_set_ctrl_flip()` ORs desired flip bits into the existing register value without clearing old bits, so flip bits may become sticky and impossible to turn off cleanly.
- Study notes: this file is useful if you care about lane/clock cross-products. The same sensor mode needs different PLL programming depending on both MIPI rate and input clock, so register tables are split along both axes.

## `sources/bpf-next/drivers/media/i2c/ov08x40.c`
- Purpose: large-feature V4L2 driver for `ov08x40`, supporting multiple resolutions, 2-lane and 4-lane CSI-2 topologies, two link-frequency families, variable-width register I/O, and burst programming for x-talk tables.
- Important symbols/config: chip ID `0x560858`, `supported_modes[]` mixes full-resolution and binned modes with different `exposure_shift`/`exposure_margin` rules, `link_freq_configs[]` select PLL programming, and custom helpers implement 8/16/24-bit register reads/writes plus burst fills.
- Dependencies: raw I2C transfers instead of regmap/CCI, V4L2 control/state APIs, ACPI/OF matching, runtime-PM, clock/regulator/GPIO infrastructure.
- Integration role: probe validates endpoint lane count and supported link frequencies, optionally powers on immediately for ACPI D0 probing, initializes the control set and media entity, and streaming performs software reset, PLL setup, global setup, mode setup, optional x-talk memory fills, control replay, and final stream enable.
- Risks: `power_on()` and `power_off()` unconditionally call `gpiod_set_value_cansleep(ov08x->reset_gpio, ...)` after treating reset GPIO as optional, so a missing reset GPIO can crash. `ov08x40_burst_fill_regs()` does not clip the last chunk to the remaining register count, so on adapters with `max_write_len` quirks it can overshoot past the intended range.
- Study notes: this is the most infrastructure-heavy file in the group. The interesting ABI detail is that frame timing math depends on mode-specific `exposure_shift`, because full-resolution modes treat VTS/exposure in half-line units while binned modes do not.
