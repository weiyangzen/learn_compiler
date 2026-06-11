# Research: sources/bpf-next/drivers/regulator/pv88090-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pv88090-regulator.c`
- Purpose: PV88090 I2C regulator driver with 3 bucks and 2 LDOs, plus IRQ-based UV/over-temp notification.
- Important symbols: `pv88090_buck_vol[]` encodes alternate BUCK2/3 voltage ranges; probe reads `CONF2` and `BUCK_FOLD_RANGE` to compute the effective range index; `pv88090_irq_handler()` broadcasts chip-level faults.
- Dependencies/integration: regmap-I2C, local header macros, regulator core, optional platform init data, optional DT matching.
- Configuration behavior: bucks support mode switching and current-limit control; LDOs are ordinary linear rails; BUCK2/3 descriptors are patched at probe based on hardware strap/config bits.
- Risks: `pv88090_regulator_info[]` is global mutable state modified at probe, so multi-device or concurrent-probe safety is weak. Fault IRQs are also chip-global, not rail-specific.
- Study notes: this file is structurally similar to `pv88080-regulator.c` but derives fewer per-variant address differences and more runtime range differences.
