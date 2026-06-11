# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- Purpose: discrete-GPU SMU13.0.0/13.0.10 backend. It binds the common SMU13 helpers to the exact PMFW ABI, table formats, overdrive behavior, I2C bridge, power-profile controls, ECC exposure, and reset semantics for this family.
- Important symbols/configuration: `smu_v13_0_0_message_map`, `smu_v13_0_0_clk_map`, `smu_v13_0_0_feature_mask_map`, `smu_v13_0_0_table_map`, `smu_v13_0_0_pwr_src_map`, and `smu_v13_0_0_workload_map` are the key ABI glue; `smu_v13_0_0_setup_pptable()` pulls combo PPT from PMFW and appends board data from VBIOS; `smu_v13_0_0_get_smu_metrics_data()` and `smu_v13_0_0_get_gpu_metrics()` define most user-visible telemetry; `smu_v13_0_0_od_edit_dpm_table()` implements the full OD sysfs policy surface.
- Dependencies: relies on SMU13 PMFW schema headers (`driver_if`, `pptable`, `ppsmc`), `smu_v13_0.c` common helpers, ATOM BIOS access, RAS helpers, and Linux I2C core. The I2C path marshals transactions through `SMU_TABLE_I2C_COMMANDS`.
- Integration role: `smu_v13_0_0_set_ppt_funcs()` installs this backend into `smu_context`, selecting the message/feature/table maps and the large `ppt_funcs` vtable that the rest of amdgpu power management calls through.
- Risks: OD state is complex and stateful across boot/suspend/user tables; many capabilities are firmware-version gated; custom power-profile parameters are positional and easy to misuse; power-limit handling mixes direct SMC limits with OD percentage override logic; I2C transfer packing assumes PMFW command limits and restart/stop semantics are encoded correctly.
- Study notes: start with `smu_v13_0_0_ppt_funcs` to see the public surface, then read `setup_pptable`, `tables_init`, `set_default_dpm_table`, metrics readers, OD handlers, and finally reset/I2C/ECC helpers.
