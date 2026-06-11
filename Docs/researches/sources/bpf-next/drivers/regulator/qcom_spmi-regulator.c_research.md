# Research: sources/bpf-next/drivers/regulator/qcom_spmi-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/qcom_spmi-regulator.c`
- Purpose: direct SPMI PMIC regulator driver for many Qualcomm PMIC blocks. It reads regulator type/subtype/revision from hardware, selects an operation model, then exposes regulators through regmap-backed regulator ops.
- Important symbols: `struct spmi_regulator_mapping` links hardware type/subtype/revision to a logical type, ops table, voltage set-point table, and HPM load threshold; `struct spmi_voltage_range`/`spmi_voltage_set_points` normalize complex hardware selector spaces into monotonic software selectors.
- Voltage handling: `spmi_regulator_select_voltage*()` chooses selectors while preferring the current range to avoid range-switch spikes; conversion helpers map software selectors to range/value pairs. Different logical types use different register layouts (`COMMON`, `FTSMPS426`, `HFSMPS`, ULT single-range encodings).
- Mode/load/OCP: multiple ops tables cover SMPS/LDO/VS/BOOST/FTSMPS/HFSMPS variants. Load is often reduced to mode switching via `hpm_min_load`. VS regulators support OCP IRQ retry logic with delayed work, and some systems can offload voltage changes to SAW hardware via `qcom,saw-reg` plus `qcom,saw-leader`.
- Integration/config: `spmi_regulator_of_parse()` consumes optional DT tuning such as `qcom,pin-ctrl-enable`, `qcom,pin-ctrl-hpm`, `qcom,vs-soft-start-strength`, `qcom,ocp-max-retries`, and `qcom,ocp-retry-delay`. Per-PMIC `spmi_regulator_data[]` tables supply base addresses, supplies, OCP IRQ names, and occasional forced type/subtype overrides.
- Dependencies: regulator core/regmap helpers, SPMI parent regmap, DT, optional syscon SAW block, IRQ/workqueue APIs. Registration is highly data-driven once `spmi_regulator_match()` succeeds.
- Risks: several `spmi_vreg_read()` callers ignore read return values, so a failed read can propagate stale/undefined control data into decisions like range detection or mode reporting. `saw_regmap` and `spmi_saw_ops` are global mutable state, which could be fragile if multiple SAW-capable devices coexist.
- Study notes: this is the richest Qualcomm regulator driver in the set. To study a specific rail, trace: DT compatible -> `spmi_regulator_data` base/name -> runtime `type/subtype` match in `supported_regulators[]` -> ops/set-points chosen for that logical type.
