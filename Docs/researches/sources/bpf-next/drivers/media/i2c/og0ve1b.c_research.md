# Research: sources/bpf-next/drivers/media/i2c/og0ve1b.c

Source group: `group-002142-a50bd86ebbac`
Grouped report: `Docs/researches/groups/group-002142-a50bd86ebbac_research.md`

## `sources/bpf-next/drivers/media/i2c/og0ve1b.c`
- Purpose: V4L2 I2C subdevice driver for the OmniVision `og0ve1b` sensor, exposing a single `640x480` monochrome `MEDIA_BUS_FMT_Y8_1X8` mode at 120 fps with runtime PM and CCI/regmap access.
- Important symbols/config: fixed `OG0VE1B_LINK_FREQ_500MHZ`, `OG0VE1B_MCLK_FREQ_24MHZ`, chip ID `0xc75645`, one hardcoded mode table `og0ve1b_640x480_120fps_mode`, and controls for `VBLANK`, exposure, analogue gain, and a 1-bit test-pattern toggle via `pre_isp`.
- Dependencies: Linux clock/regulator/GPIO/runtime-PM APIs, V4L2 subdev/control/fwnode helpers, and CCI helpers (`cci_read`, `cci_write`, `cci_multi_reg_write`) over I2C.
- Integration role: probe validates DT endpoint link frequency, gets regulators/clock/reset GPIO, powers up to read chip ID and `pre_isp`, initializes media entity + subdev state, then uses `enable_streams`/`disable_streams` for the V4L2 streaming path.
- Risks: pixel-rate is computed as `link_freq / bpp` and hardware config does not validate CSI-2 lane count, so timing metadata may be wrong if the sensor is not effectively treated as a 1-lane source. The driver is also single-mode only, so all format negotiation collapses to that one table.
- Study notes: the control path is conventional for modern sensor drivers: `VBLANK` dynamically shrinks/grows exposure range, controls are only pushed when runtime-PM says the device is active, and stream-on does reset -> mode table -> control replay -> mode-select.
