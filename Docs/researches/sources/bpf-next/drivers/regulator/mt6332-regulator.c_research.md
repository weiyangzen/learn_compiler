# Research: sources/bpf-next/drivers/regulator/mt6332-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6332-regulator.c`
- Purpose: MediaTek MT6332 regulator driver, structurally similar to MT6331/MT6323 but with a different mix of bucks, a boost rail, a linear VSRAM LDO, and AO LDOs.
- Important symbols/config: `struct mt6332_regulator_info` matches the MT6331 shape; macros cover BUCK, linear-range LDO, table LDO, AO LDO, and fixed rails; `mt6332_get_status()` can use either query-enable bits or dedicated status-register bits.
- Dependencies/integration: uses MT6397 core + MT6332 register headers; probe switches BUCK VSEL banks with `mt6332_set_buck_vosel_reg()`, rejects unsupported chip revision `0x10`, then registers all descriptors.
- Risks/study notes: the interesting distinction here is `MT6332_LDO_LINEAR`, used for `VSRAM_DVFS2`, which behaves more like a BUCK-backed linear-range rail with low-power mode support. Descriptor mutation of `vsel_reg` at probe follows the same hardware-control pattern as the other MediaTek PMIC drivers.
