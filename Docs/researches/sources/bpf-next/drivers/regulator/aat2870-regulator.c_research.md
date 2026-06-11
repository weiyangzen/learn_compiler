# Research: sources/bpf-next/drivers/regulator/aat2870-regulator.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/regulator/aat2870-regulator.c`
- Purpose: platform regulator driver for four AAT2870 LDOs, using the parent MFD’s register read/update callbacks instead of regmap.
- Important symbols: `struct aat2870_regulator`, LDO ops, shared voltage table `aat2870_ldo_voltages`, descriptor macro `AAT2870_LDO`, helper `aat2870_get_regulator()`, and probe `aat2870_regulator_probe()`.
- Dependencies: `mfd/aat2870.h`, parent `struct aat2870_data` methods `read` and `update`, regulator core, and platform data for init constraints.
- Integration role: each platform device instance corresponds to one regulator ID; the driver derives enable/vsel register fields from `pdev->id` and registers the matching descriptor.
- Risks: `aat2870_get_regulator()` mutates static shared descriptor/state objects on each probe, which is safe only if instances are homogeneous and not probed concurrently in conflicting ways. Bitfield selection logic is compact but easy to get wrong when extending to new IDs.
- Study notes: this is a good example of an older per-instance platform regulator driver without regmap abstraction.
