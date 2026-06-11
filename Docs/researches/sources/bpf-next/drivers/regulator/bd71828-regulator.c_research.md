# Research: sources/bpf-next/drivers/regulator/bd71828-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd71828-regulator.c`
- Purpose: shared regulator driver for ROHM BD71828 and BD72720 PMIC families, with per-chip static regulator inventories and optional register initialization sequences.
- Important symbols/configuration: `struct reg_init` and `struct bd71828_regulator_data` combine descriptor, DVS config, and post-registration register pokes. Voltage spaces are modeled with `linear_range` arrays for each buck/LDO family. `buck_set_hw_dvs_levels()` forwards DT DVS settings into `rohm_regulator_set_dvs_levels()`. `bd71828_ldo6_parse_dt()` is a special callback because LDO6 is fixed-voltage and only per-state enable bits are configurable. BD72720 also has `bd72720_buck10_ldon_head_mode()` which can replace BUCK10 voltage ops with enable-only ops based on `rohm,ldon-head-microvolt`.
- Dependencies: ROHM BD71828 and BD72720 MFD register definitions, regulator core, DT parsing, regmap.
- Integration role: `bd71828_probe()` clones the chosen static descriptor table with `devm_kmemdup()`, optionally mutates BD72720 BUCK10 behavior from DT, registers all regulators, then applies each regulator’s `reg_inits`.
- Risks: heavy per-chip data duplication means descriptor drift is possible. BUCK10 on BD72720 has a documented mode switch where normal voltage semantics stop applying; the driver only partially models this by swapping ops, so downstream expectations must match the DT mode. Some regulators expose only single-voltage-but-per-state-enable behavior, which is easy to misread from the generic DVS plumbing.
- Study notes: the clean pattern here is “clone template, patch per-instance from DT, register, then run init writes.” That differs from older drivers that mutate global static descriptors in place.
