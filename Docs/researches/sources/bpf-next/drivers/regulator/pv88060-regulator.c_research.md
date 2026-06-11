# Research: sources/bpf-next/drivers/regulator/pv88060-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pv88060-regulator.c`
- Purpose: PV88060 I2C regulator driver exposing 1 buck, 7 LDOs, and 6 switch outputs with optional IRQ-based under-voltage and over-temperature notifications.
- Important symbols: `struct pv88060_regulator` adds a config register pointer for buck mode control; `PV88060_BUCK/LDO/SW` macros build descriptors; `pv88060_irq_handler()` fan-outs global fault events to all registered rails.
- Dependencies/integration: depends on local header register definitions, regmap-I2C, threaded IRQ, regulator core, and optional platform-provided `regulator_init_data`.
- Configuration behavior: buck supports mode switching and current-limit selection through `CONF1`; LDOs are linear voltage regulators; SW rails are fixed-voltage enable-only regulators.
- Risks: driver treats UV/over-temp as chip-global events and notifies every regulator, which may be coarse but intentional. `regmap_config` has no `max_register`, so access bounds rely on caller discipline.
- Study notes: this is a compact example of descriptor-driven PMIC support with minimal per-rail custom logic.
