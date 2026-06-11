# Research: sources/bpf-next/drivers/regulator/qcom_smd-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/qcom_smd-regulator.c`
- Purpose: Qualcomm SMD RPM regulator driver. It sends small key/value request arrays over the SMD RPM transport for enable, voltage, and load control.
- Important symbols: `struct qcom_rpm_reg` holds RPM type/id, cached state, and per-field dirty bits; `struct rpm_regulator_req` is the on-wire triplet `{ key, nbytes, value }`; keys are `"swen"`, `"uv"`, and `"ma"`.
- Request flow: `rpm_reg_write_active()` batches only the modified fields and suppresses voltage/load writes while disabled. `enable`, `disable`, `set_voltage`, and `set_load` update local state first, then roll back on RPM write failure.
- Integration/config: descriptor templates (`pm8998_ftsmps`, `pm660_pldo660`, `rpm_switch_ops`, etc.) define voltage tables and operation sets; `rpm_regulator_init_vreg()` matches child-node names against per-PMIC tables and clones the matching `regulator_desc`.
- Dependencies: regulator core, DT child nodes, and `linux/soc/qcom/smd-rpm.h`. The static `smd_vreg_rpm` enforces that all bound instances share the same parent RPM transport object.
- Risks: there is no locking around the cached state or the global `smd_vreg_rpm`. `rpm_reg_set_voltage()` writes `min_uV` directly and ignores `max_uV`, so it depends on regulator-core call patterns and descriptor ranges to keep requests sane.
- Study notes: compared with `qcom_rpm-regulator.c`, this file is simpler on the wire: no bit packing, just coarse RPM keys. Most platform variation again lives in the large PMIC-to-regulator tables.
