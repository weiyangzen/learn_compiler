# Research: sources/bpf-next/drivers/regulator/rt5120-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt5120-regulator.c`
- Purpose: platform regulator driver for RT5120 exposing six rails (four bucks, one LDO, one EXTEN), with descriptors built dynamically because some rails are fixed by DT constraints rather than chip-programmable.
- Important symbols/configuration: `rt5120_fillin_regulator_desc()` synthesizes per-rail descriptors; only `buck1` has adjustable voltage and suspend-voltage programming, while others are treated as fixed-voltage outputs whose `fixed_uV` comes from parsed regulator constraints. Error reporting aggregates PG/UV/OV block reads plus hot-die status.
- Dependencies/integration: parent regmap, OF regulator matching via `rt5120_regu_match[]`, and DT booleans `"richtek,enable-undervolt-hiccup"` / `"richtek,enable-overvolt-hiccup"` for protection mode.
- Risks: non-buck1 rails are assumed fixed from DT and validation rejects variable min/max constraints; misdescribed DT will fail probe. `regmap_raw_read()` over registers 0x03-0x05 assumes packed status layout.
- Study notes: probe order is property init, DT parse, then registration; most board customization happens before any regulator is registered.
