# Research: sources/bpf-next/drivers/regulator/max77650-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77650-regulator.c`
- Purpose: regulator child driver for MAX77650/MAX77651 PMICs, exposing one LDO and three SBB rails with chip-revision-specific voltage behavior.
- Important symbols/config: custom enable semantics come from `max77650_regulator_is_enabled/enable/disable` using `regB` and `MAX77650_REGULATOR_EN_CTRL_MASK`; MAX77651 SBB1 uses pickable linear ranges via `max77651_sbb1_volt_ranges[]`; probe reads `MAX77650_REG_CID` to choose between MAX77650 and MAX77651 descriptor variants.
- Dependencies/integration: platform driver under `max77650` MFD; borrows parent regmap and OF node when child lacks one; current-limit and active-discharge handling are mostly generic regmap helpers.
- Risks/study notes: enable-state logic treats anything except explicit `MAX77650_REGULATOR_DISABLED` as enabled, matching hardware encoding but easy to misread; SBB descriptor selection is runtime and CID-dependent, so incorrect CID decode would silently register wrong voltage tables.
