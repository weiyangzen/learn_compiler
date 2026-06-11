# Research: sources/bpf-next/drivers/regulator/pfuze100-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pfuze100-regulator.c`
- Purpose: large multi-variant Freescale/NXP PFUZE100/200/3000/3001 regulator driver with per-chip descriptor sets, DT parsing, ramp-delay support, and optional system power-off preparation.
- Important symbols: `struct pfuze_regulator` adds standby metadata and `sw_reg`; `pfuze*_regulators[]` define per-chip rail maps; `pfuze_parse_regulators_dt()` uses `of_regulator_match()`; `pfuze_power_off_prepare()` rewrites modes for shutdown.
- Dependencies/integration: I2C/regmap, DT compatibles `fsl,pfuze100/200/3000/3001`, optional flags `fsl,pfuze-support-disable-sw` and `fsl,pmic-stby-poweroff`, regulator core, sys-off framework.
- Configuration behavior: probe identifies the chip, selects the matching descriptor table, patches voltage tables for some switches based on live register bits, and optionally enables SW disable semantics for old DT compatibility.
- Risks: `pfuze_matches` is a global mutable pointer set during probe, so multiple devices probing concurrently could race on DT match storage. Power-off prepare also ignores regmap write return values.
- Study notes: this is an older-style regulator driver with heavy macro generation and external DT matching arrays rather than per-descriptor `of_match` only.
