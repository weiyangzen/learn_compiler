# Research: sources/bpf-next/drivers/regulator/vctrl-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/vctrl-regulator.c`
- Purpose: synthetic “voltage controlled regulator” that translates an output rail request into a control-supply voltage request on another regulator named `"ctrl"`.
- Key symbols/config: `vctrl_parse_dt()` consumes `regulator-min/max-microvolt`, `ctrl-voltage-range`, optional `ovp-threshold-percent`, and `min-slew-down-rate`; continuous supplies use `vctrl_ops_cont`, discrete supplies build `vtable[]` via `vctrl_init_vtable()` and use selector-based ops with precomputed OVP-safe downward steps.
- Integration, risks, study notes: depends on one upstream regulator consumer (`devm_regulator_get(..., "ctrl")`) and then hands that relation to the regulator core using `supply_name = "ctrl"`; visible bug risk in `vctrl_set_voltage_sel()` because it updates `vctrl->sel` before computing the sleep delay, making the computed delta zero; selector initialization also assumes the current control voltage exactly matches one table entry.
