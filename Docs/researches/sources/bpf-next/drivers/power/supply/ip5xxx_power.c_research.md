# Research: sources/bpf-next/drivers/power/supply/ip5xxx_power.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/ip5xxx_power.c`
- Purpose: combined battery/boost driver for Injoinic IP5xxx power-bank ICs, exposing one battery `power_supply` and one USB/boost `power_supply`.
- Important symbols/config: `struct ip5xxx` caches a large per-variant `regmap_field` layout; `ip5xxx_initialize()` reprograms wake/shutdown behavior after any bus error because the IC loses state in shutdown; `ip51xx_fields` and `ip5306_fields` describe incompatible register maps and scaling constants.
- Dependencies/integration: I2C + regmap-field heavy; DT match data selects the variant-specific field table; registers `"ip5xxx-battery"` and `"ip5xxx-boost"` supplies against the same firmware node.
- Risks/study notes: battery properties are advertised unconditionally, but some variants mark ADC/status fields unsupported, so queries can fail with `-EOPNOTSUPP`; setters do little bounds validation beyond coarse arithmetic; the re-init-on-error model is central to understanding failures on sleepy/shutdown-prone hardware.
