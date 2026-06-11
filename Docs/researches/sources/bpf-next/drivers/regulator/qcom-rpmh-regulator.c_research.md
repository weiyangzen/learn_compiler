# Research: sources/bpf-next/drivers/regulator/qcom-rpmh-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/qcom-rpmh-regulator.c`
- Purpose: Qualcomm RPMh-backed regulator driver for many PMIC families. It binds DT child nodes to regulator framework instances and translates enable/voltage/mode/bypass operations into RPMh TCS writes.
- Important symbols: `enum rpmh_regulator_type` distinguishes `VRM` vs `XOB`; `struct rpmh_vreg_hw_data` is the per-regulator-class template carrying ops, linear ranges, HPM load threshold, PMIC mode maps, and DT mode mapping; `struct rpmh_vreg` holds runtime cached state.
- Request flow: `rpmh_regulator_send_request()` chooses synchronous `rpmh_write()` vs async `rpmh_write_async()` depending on operation and `qcom,always-wait-for-ack`. Voltage writes use `RPMH_REGULATOR_REG_VRM_VOLTAGE` and convert framework uV to hardware mV.
- Integration/config: `rpmh_regulator_init_vreg()` matches child node names against large per-PMIC tables, derives RPMh resource names via `vreg_rsc_name_lookup` plus `qcom,pmic-id`, resolves addresses through `cmd_db_read_addr()`, and registers regulators with DT constraints from `of_get_regulator_init_data()`.
- Dependency surface: regulator core, DT regulator parsing, Qualcomm `cmd-db`, and RPMh transport. The large `pm*_*_vreg_data[]` arrays are effectively the ABI between DT compatibles and supported rails.
- Risks: runtime state is mostly cached, not read back from hardware; cached voltage is only pushed on enable if the regulator started in the sentinel disabled state. `rpmh_regulator_vrm_set_mode_bypass()` hardcodes `PMIC4_BOB_MODE_PASS` for bypass even though PMIC5 defines a different pass constant, which is worth verifying for PMIC5 BOB semantics.
- Study notes: most maintenance is table-driven. When adding a PMIC, the key work is choosing the right `rpmh_vreg_hw_data`, supply names, resource-name format, and `of_map_mode`/`pmic_mode_map` pairing.
