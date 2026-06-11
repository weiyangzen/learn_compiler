# Research: sources/bpf-next/drivers/power/supply/ltc4162-l-charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/ltc4162-l-charger.c`
- Purpose: regmap-based charger driver for LTC4162-L/F/S and LTC4015, exposing charger input state plus programmable charge/input limits and custom sysfs telemetry.
- Important symbols/config: per-chip behavior is abstracted by `struct ltc4162l_chip_info` for VBAT/VCHARGE/temperature scaling; chemistry and cell count are read from `LTC4162L_CHEM_CELLS_REG`; writable properties include max charge current/voltage, input current limit, and termination current; sysfs adds `charge_status`, `vbat`, `vbat_avg`, `ibat`, `force_telemetry`, and `arm_ship_mode`.
- Dependencies/integration: I2C SMBus word data + regmap, DT/I2C match data for chip variant, device properties `lltc,rsnsb-micro-ohms`, `lltc,rsnsi-micro-ohms`, optional `lltc,cell-count`, and SMBus alert handling via `.alert`.
- Risks/study notes: `get_property()` correctly uses chip-specific `get_vcharge`, but `set_property()` hard-codes `ltc4162l_set_vcharge()` instead of `chip_info->set_vcharge()`, which is a visible mismatch for `ltc4015`; several probe-time `regmap_write()` calls ignore failures; `POWER_SUPPLY_PROP_VOLTAGE_NOW` is wired to input voltage (`VIN`) because the exposed device is a charger supply, not a battery supply.
