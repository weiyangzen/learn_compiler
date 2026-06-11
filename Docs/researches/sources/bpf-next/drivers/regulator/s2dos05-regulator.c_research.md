# Research: sources/bpf-next/drivers/regulator/s2dos05-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/s2dos05-regulator.c`
- Purpose: platform regulator driver for Samsung `s2dos05`, registering four LDOs and one buck from an MFD-provided PMIC regmap.
- Key symbols/config: macro-generated `BUCK_DESC`/`LDO_DESC` fill `struct regulator_desc`; a single `s2dos05_ops` handles linear voltage mapping, enable/disable, and active discharge; register/bit definitions come from `<linux/regulator/s2dos05.h>` and `<linux/mfd/samsung/core.h>`.
- Dependencies/integration/risk notes: integrates as a child `platform_driver`, reading `iodev->regmap_pmic` from parent `sec_pmic_dev`; `device_set_of_node_from_dev()` backfills DT context when child lacks its own node; risks are mostly descriptor/header coupling and macro opacity, since all rail-specific behavior is encoded in constants rather than explicit code paths.
