# Research: sources/bpf-next/drivers/input/joystick/Kconfig

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/joystick/Kconfig`
- Purpose: Kconfig menu for higher-level joystick/gamepad drivers.
- Important symbols/configuration: `INPUT_JOYSTICK` menu root, many protocol/transport-specific drivers, repeated `select GAMEPORT` or `select SERIO/USB/I2C/...`, optional FF/LED subfeatures like `JOYSTICK_XPAD_FF`, `JOYSTICK_PSXPAD_SPI_FF`.
- Dependencies: a wide set of buses/subsystems; some drivers explicitly select `INPUT_FF_MEMLESS` or `INPUT_SPARSEKMAP`.
- Integration role: controls which joystick drivers are built above generic input/gameport infrastructure.
- Risks/study notes: this menu is capability-heavy and mixes legacy gameport, serial, USB, I2C, SPI, platform, and parport devices; useful for mapping driver dependencies before reading code.
