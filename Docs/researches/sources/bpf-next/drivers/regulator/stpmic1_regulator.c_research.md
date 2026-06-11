# Research: sources/bpf-next/drivers/regulator/stpmic1_regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/stpmic1_regulator.c`
- Purpose: STPMIC1 PMIC regulator driver covering bucks, LDOs, VREF_DDR, boost, and power-switch outputs, with mask-reset and over-current support.
- Key symbols/config: `stpmic1_regulator_cfg` wraps `regulator_desc` plus mask-reset and ICC register metadata; large descriptor macros encode rail-specific linear ranges, bypass for `LDO3`, fixed outputs for `LDO4`/boost/switches, buck mode mapping, pull-down, and active discharge; `stpmic1_set_icc()` currently supports only enabling protection mode, not configurable current limits.
- Dependencies/integration/risk notes: integrates with parent `stpmic1` MFD/regmap, DT `of_regulator_match()`, and optional IRQ per regulator for over-current notifications; registration additionally applies `st,mask-reset` DT property and threaded IRQ handlers; risks are policy limitations in OCP handling, reliance on many hardware macros from `stpmic1.h`, and strict ordering between `stpmic1_matches[]` and `stpmic1_regulator_cfgs[]`.
