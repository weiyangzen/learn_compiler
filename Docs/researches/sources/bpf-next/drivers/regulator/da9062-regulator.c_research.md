# Research: sources/bpf-next/drivers/regulator/da9062-regulator.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9062-regulator.c`
- Purpose: platform regulator driver for Dialog DA9061/DA9062 PMICs, registering BUCK/LDO rails with Linux regulator core and mapping chip-specific register fields into generic regulator ops.
- Important symbols: `da9062_regulator_info` carries `regulator_desc` plus `reg_field`s for mode/suspend/sleep/overcurrent; `local_da9061_regulator_info[]` and `local_da9062_regulator_info[]` are the static capability tables; `da9062_buck_ops`/`da9062_ldo_ops` define supported regulator callbacks.
- Configuration: per-rail voltage/current ranges, enable/vsel/csel registers, suspend voltage register, and sleep/suspend mode bitfields are all hardcoded in the info tables. DT matching relies on `of_match` names like `buck1`/`ldo1` under `regulators`.
- Dependencies: regulator core helpers (`regulator_*_regmap`), `regmap_field`, parent MFD core `struct da9062`, register definitions from `linux/mfd/da9062/registers.h`, and DT mode constants from `dlg,da9063-regulator.h`.
- Integration role: `da9062_regulator_probe()` picks the proper table by `chip->chip_type`, allocates per-rail `regmap_field`s, registers each regulator, and optionally wires the `"LDO_LIM"` IRQ so LDO overcurrent status bits in `STATUS_D` become regulator notifier events.
- Risks/study notes: `da9062_buck_set_suspend_mode()` writes `regl->mode` rather than a distinct suspend-mode field, so suspend mode shares the normal mode register path by design; `da9062_buck_get_mode()` falls back to `sleep` bit interpretation for unrecognized mode values; `oc_event` exists only for LDOs in the visible tables.
