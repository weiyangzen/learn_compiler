# Research: sources/bpf-next/drivers/regulator/act8945a-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/act8945a-regulator.c`
- Platform regulator driver for the ACT8945A PMIC, using a parent-provided regmap instead of instantiating I2C access locally. It registers 3 DCDCs and 4 LDOs, with alternate DCDC VSET registers selected by `active-semi,vsel-high`.
- Key symbols are `struct act8945a_pmic`, `act8945a_voltage_ranges[]`, the `ACT89xx_REG` descriptor macro, and the suspend/mode helpers. `op_mode[]` caches the last programmed regulator mode per rail.
- Dependencies: parent regmap, regulator core, DT bindings (`active-semi,8945a-regulator.h`), platform bus, and PM ops/shutdown hooks.
- Integration role: `probe()` clones the parent OF node onto the child platform device, registers all regulators, and unlocks expert registers. Suspend and shutdown do not directly disable rails; they program `ACT8945A_SYS_CTRL` so the PMIC reacts on the next `PWRHLD` transition.
- Risks/quirks: `get_mode()` returns the cached `op_mode[]` shadow, not a fresh hardware read, so external changes would be invisible; mode mapping intentionally collapses DT “fixed” and “normal” into `REGULATOR_MODE_NORMAL`.
- Study notes: compared with `act8865-regulator.c`, this driver is much narrower and cleaner because it serves only one PMIC family and relies on a parent MFD-style regmap.
