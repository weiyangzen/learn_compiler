# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-abt-y030xx067a.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-abt-y030xx067a.c`
- Purpose: SPI + regmap DRM panel driver for the ABT Y030XX067A 320x480 DPI LCD.
- Important symbols: `struct y030xx067a_info` stores mode table and bus metadata; `y030xx067a_init_sequence[]` is the register-programming blob; panel ops implement `prepare/unprepare/enable/disable/get_modes`.
- Dependencies: SPI regmap, regulator, reset GPIO, DRM panel core, optional OF backlight, media-bus-format descriptors.
- Integration role: registers a DPI connector panel with two fixed modes (60/50 Hz), supplies physical dimensions, RGB888 bus format, and bus flags.
- Risks: init sequence is opaque hardware magic with no readback/validation; probe relies on OF match data being present; enable path assumes `REG06_XPSAVE` flips panel display state correctly.
- Study notes: a clean example of a small regmap-backed panel; the mode metadata and bus flags are as important as the init sequence.
