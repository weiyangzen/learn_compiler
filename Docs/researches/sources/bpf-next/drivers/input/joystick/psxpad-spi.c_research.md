# Research: sources/bpf-next/drivers/input/joystick/psxpad-spi.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/psxpad-spi.c`
- Purpose: SPI-connected PlayStation 1/2 joypad driver with optional rumble support when `CONFIG_JOYSTICK_PSXPAD_SPI_FF` is enabled.
- Important symbols/config: LSBFIRST protocol handled via `REVERSE_BIT`; fixed poll/config command buffers; `psxpad_spi_poll()` sends the poll frame, interprets digital (`0x82`) or analog (`0xCE`) replies, and reports buttons/sticks. FF path uses memless `FF_RUMBLE`.
- Dependencies/integration: SPI core, input polling API, runtime PM. Probe forces `SPI_MODE_3`, 8-bit words, and mutates controller `min_speed_hz/max_speed_hz` to 125 kHz before `spi_setup()`.
- Risks/study notes: per-poll call to `psxpad_control_motor()` re-enters config mode every cycle when FF is compiled in, which is expensive and worth scrutinizing; driver does not appear to call `spi_set_drvdata()`, yet suspend retrieves data with `spi_get_drvdata()`; reply handling only covers two known response modes.
