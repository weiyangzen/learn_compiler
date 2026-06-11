# Research: sources/bpf-next/drivers/regulator/bd71815-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd71815-regulator.c`
- Purpose: ROHM BD71815 PMIC regulator driver covering bucks, LDOs, fixed rails, and WLED current control, with explicit DVS/state-machine support.
- Important symbols/configuration: `struct bd71815_regulator` wraps `regulator_desc` plus `rohm_dvs_config`; DVS tables `buck*_dvs`, `ldo*_dvs`, `dvref_dvs`; special parsing callbacks `set_hw_dvs_levels()` and `buck12_set_hw_dvs_levels()`; custom BUCK1/2 selector handlers `bd7181x_buck12_get_voltage_sel()` / `_set_voltage_sel()` because those rails have dual voltage registers and optional HW-state selection. Macros `BD71815_*_REG` generate descriptors.
- Dependencies: ROHM MFD headers (`rohm-generic.h`, `rohm-bd71815.h`), regulator core/regmap helpers, optional GPIO from firmware node for LDO4 enable.
- Integration role: `bd7181x_probe()` pulls parent regmap, disables `RESTARTEN` in `BD71815_REG_PWRCTRL`, optionally binds `rohm,vsel` GPIO to LDO4, and registers `BD71815_REGULATOR_CNT` descriptors. DT properties like `rohm,dvs-*-voltage` drive state-specific voltage programming.
- Risks: BUCK1/2 logic is subtle. When HW-state DVS is used, software voltage writes only target RUN voltage; suspend/LPSR changes at runtime are intentionally unsupported. The LED current path contains a hardware workaround for spurious enable-state flips after current-limit writes, suggesting fragile silicon behavior.
- Study notes: if reviewing behavior, focus on BUCK1/2 dual-register semantics and the interaction between DT-provided DVS levels and `BD71815_BUCK_STBY_DVS`.
