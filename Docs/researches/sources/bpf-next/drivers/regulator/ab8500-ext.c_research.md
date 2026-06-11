# Research: sources/bpf-next/drivers/regulator/ab8500-ext.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/regulator/ab8500-ext.c`
- Purpose: driver for AB8500 external fixed regulators `VEXTSUPPLY1..3`, including SW/HW control mode handling and fixed-voltage validation.
- Important symbols: `struct ab8500_ext_regulator_info`, per-regulator `ab8500_ext_regulator_info[]`, fixed constraints in `ab8500_ext_regulators[]`, ops implementing enable/disable/is_enabled/mode/set_voltage/list_voltage`, and probe `ab8500_ext_regulator_probe()`.
- Dependencies: AB8500/ABX500 MFD APIs such as `abx500_mask_and_set_register_interruptible()` and `abx500_get_register_interruptible()`, OF matching, regulator framework constraints, and AB8500 revision helpers.
- Integration role: registers all three external supplies from one platform device and translates regulator framework operations into shared PMIC control-register writes.
- Risks: like several older drivers here, it mutates global static regulator descriptors/state during probe, including a revision-specific inversion fix for `VEXTSUPPLY3` on AB8500 2.x. `set_voltage` only accepts exactly the constrained fixed voltage, so misconfigured board constraints fail hard.
- Study notes: the distinction among `update_val`, `update_val_hp`, `update_val_lp`, and `update_val_hw` is the main behavior to understand; this file is more about mode/control semantics than voltage programming.
