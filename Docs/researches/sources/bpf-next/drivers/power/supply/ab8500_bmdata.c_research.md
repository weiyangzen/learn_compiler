# Research: sources/bpf-next/drivers/power/supply/ab8500_bmdata.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/ab8500_bmdata.c`
- Purpose: default policy/configuration source for AB8500 battery management plus DT battery-info normalization.
- Important symbols: default OCV table `ocv_cap_tbl`, temperature-to-resistance table `temp_to_batres_tbl_thermistor`, maintenance table `ab8500_maint_charg_table`, static defaults for capacity/FG/maximization/charger parameters, global `ab8500_bm_data`, and `ab8500_bm_of_probe()/remove()`.
- Dependencies/configuration: depends on `power_supply_get_battery_info()` data from firmware/DT and fills in missing fields with safe defaults.
- Integration role: shared initialization layer consumed by the rest of the AB8500 stack; `ab8500_bm_data` is referenced directly by charger/temperature/algorithm code.
- Risks: `if (bi->charge_term_current_ua)` unconditionally overwrites any nonzero termination current with `200000`, which looks like a logic bug and likely should have been a missing-value check. Defaults are global rather than per-instance, so multiple devices would share mutated state.
- Study notes: this file is policy-heavy rather than hardware-heavy. It is the place to audit default charge limits, maintenance behavior, and OCV calibration assumptions.
