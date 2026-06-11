# Research: sources/bpf-next/drivers/regulator/max8997-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/max8997-regulator.c`
- Purpose: regulator driver for MAX8997/MAX8966 PMICs, exposing LDOs, BUCKs, 32KHz outputs, SAFEOUT rails, and charger/current-limit controls through the Linux regulator framework.
- Important symbols/config: `struct max8997_data` caches GPIO-DVS state and suspend snapshots; `reg_voltage_map[]` and `safeoutvolt[]` define selector mappings; `max8997_get_enable_register()` / `max8997_get_voltage_register()` centralize register layout; DT properties include `max8997,pmic-buck{1,2,5}-uses-gpio-dvs`, `...default-dvs-idx`, `...buck{1,2,5}-dvs-voltage`, and `...ignore-gpiodvs-side-effect`.
- Dependencies/integration: depends on the MAX8997 MFD (`max8997_dev`, `max8997_read_reg/update_reg/write_reg`), GPIO descriptors for BUCK1/2/5 DVS pins, and regulator OF helpers; probe preprograms DVS slots, configures ramping, then registers only the regulators listed in platform/DT data.
- Risks/study notes: GPIO-DVS handling is the core complexity, especially `max8997_assess_side_effect()` and `max8997_set_voltage_buck()` which trade requested voltage against collateral changes on other bucks; the driver mutates the global `regulators[]` descriptors at probe time (`n_voltages`, `volt_table`), assumes DT always supplies buck voltage arrays even without GPIO-DVS, and ignores some init-time `max8997_update_reg()` return values.
