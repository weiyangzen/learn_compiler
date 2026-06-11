# Research: sources/bpf-next/drivers/power/supply/bd71828-power.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/bd71828-power.c`
- Purpose: combined AC-input and battery power-supply driver for ROHM BD71815, BD71828, and BD72720 PMICs, with a register-map abstraction over variant differences.
- Important symbols/configuration: `struct pwr_regs` is the core portability layer mapping per-chip register addresses/masks; `struct bd71828_power` stores function pointers for temperature conversion and battery-insert detection plus current scaling derived from the sense resistor property.
- Dependencies: parent MFD regmap (`"wrap-map"` for BD72720), power-supply core, firmware property `rohm,charger-sense-resistor-micro-ohms`, and many named platform IRQs mapped to small `power_supply_changed()` handlers.
- Integration role: `probe()` selects variant tables/functions from platform ID data, computes current scaling, runs `bd71828_init_hardware()`, registers separate mains and battery supplies, and then requests all relevant IRQs by name.
- Risks/study notes: the file is register-decoding heavy and correctness depends on `pwr_regs`; battery charge-state mapping is hard-coded from `CHG_STATE` values; notable details visible here include duplicated `POWER_SUPPLY_PROP_HEALTH` in `bd71828_battery_props` and a `bd71815_get_temp()` path that computes a local temperature value but never stores it to `*temp`.
