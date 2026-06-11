# Research: sources/bpf-next/drivers/iio/addac/Kconfig

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/addac/Kconfig`
- Purpose: Kconfig menu for IIO analog-in/analog-out combined devices.
- Important symbols/config: `AD74115`, `AD74413R`, and `STX104` tristates with bus/platform dependencies and selected helper subsystems (`CRC8`, `IIO_TRIGGERED_BUFFER`, `REGMAP_SPI`, GPIO/I8254 helpers).
- Dependencies: Linux Kconfig subsystem; build-time gating only.
- Integration role: declares which ADDAC drivers can be enabled and which helper subsystems they pull in.
- Risks: feature exposure is entirely build-time; `STX104` is constrained to `PC104 && X86`.
- Study notes: entries are alphabetized and match the corresponding `Makefile` objects.
