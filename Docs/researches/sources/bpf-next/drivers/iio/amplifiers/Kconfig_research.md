# Research: sources/bpf-next/drivers/iio/amplifiers/Kconfig

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/amplifiers/Kconfig`
- Purpose: Kconfig menu for gain amplifiers/attenuators in the IIO tree.
- Important symbols/config: `AD8366`, `ADA4250`, `ADL8113`, `HMC425` tristates with their bus/GPIO/regmap requirements.
- Dependencies: Kconfig only.
- Integration role: enables/disables amplifier-class drivers and pulls required helper subsystems.
- Risks: none in-file.
- Study notes: `AD8366` is the entry relevant to the source subset here and intentionally covers multiple compatible parts.
