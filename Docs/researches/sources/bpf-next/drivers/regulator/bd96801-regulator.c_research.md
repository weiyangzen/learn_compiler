# Research: sources/bpf-next/drivers/regulator/bd96801-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd96801-regulator.c`
- Purpose: basic regulator driver for ROHM BD96801/BD96802/BD96805/BD96806 scalable PMICs, intentionally limited to non-STBY configuration paths plus IRQ-based fault reporting.
- Important symbols/configuration: chip families are modeled as `bd96801_pmic_data` templates (`bd96801_data`, `bd96802_data`, `bd96805_data`, `bd96806_data`). `struct bd96801_regulator_data` combines descriptor, initial-voltage range metadata for bucks, per-regulator IRQ templates, and LDO mode/error state. Bucks use two-part voltage computation: initial voltage from `BD96801_INT_VOUT_BASE_REG + id`, plus tuning from the runtime VSEL register; `bd96801_list_voltage_lr()` combines them. LDOs can switch into SD/DDR table-based modes via `get_ldo_initial_voltage()`. `bd96801_irqinfo` templates define named INTB/ERRB handlers per protection class.
- Dependencies: ROHM generic + BD96801 MFD definitions, regulator core and IRQ helper API, regmap, DT.
- Integration role: `bd96801_probe()` clones the chip template, deep-copies IRQ metadata, finds the parent regmap, checks whether a global `errb` interrupt exists, walks DT regulator nodes to cache initial voltages and apply `rohm,keep-on-stby`, registers each regulator, and binds per-regulator INTB IRQs plus optional ERRB/global fault IRQs.
- Risks: the file explicitly does not support STBY-state configuration beyond `keep-on-stby`, and the header comment explains that protection-limit programming would need state-transition synchronization not implemented here. `devm_kmemdup()` always uses `sizeof(bd96801_data)` even for other chip templates; that works only if all template structs are layout-compatible and no larger than `bd96801_data`. Fault signaling is split across INTB and optional ERRB namespaces, so platform IRQ naming must match exactly.
- Study notes: the most important conceptual point is the split between “initial voltage” and “tuning voltage” on bucks. Also note the intentional product scope limitation around STBY mode.
