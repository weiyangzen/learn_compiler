# Research: sources/bpf-next/drivers/regulator/pv88090-regulator.h

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pv88090-regulator.h`
- Purpose: register/mask definitions for the PV88090 driver.
- Important symbols: event/mask registers, BUCK/LDO config addresses, voltage and enable masks, BUCK mode/current-limit masks, VDAC range and fold-range gain bits.
- Dependencies/integration: directly included by `pv88090-regulator.c`; defines the ABI surface for dynamic BUCK2/3 voltage-range decoding.
- Risks: `PV88090_REG_LDO3_CONT` is defined but unused in the visible driver, suggesting either shared header ancestry or future expansion.
- Study notes: the `BUCK_FOLD_RANGE` fields matter because the `.c` file composes them with per-buck `CONF2` to select one of three voltage tables.
