# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.c

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.c`
- Purpose: Vega20/SMU11 manager with its own MP1 message transport, table transfer helpers, feature toggles, and activity-monitor coefficient table support.
- Important symbols/config: MP aperture/address constants, `vega20_wait_for_response`, `vega20_send_msg_to_smc{,_with_parameter}`, `vega20_copy_table_{from,to}_smc`, `vega20_set/get_activity_monitor_coeff`, `vega20_set_pptable_driver_address`, and `vega20_smu_funcs`.
- Dependencies/integration: uses SOC15/MP1 MMIO macros, `smu11_driver_if.h` table types, `amdgpu_bo_*`, HDP cache ops, `smu_v11_0_i2c_control_{init,fini}`, and `smu7_convert_fw_type_to_cgs` for firmware lookup.
- Risks/study notes: direct register protocol is sensitive to exact response semantics; hardcoded SMN/aperture constants are ABI-critical. Visible cleanup bug risk: if `smu_v11_0_i2c_control_init()` fails, the just-allocated `TABLE_ACTIVITY_MONITOR_COEFF` buffer is not freed on the `err4` path. This file is the clearest example of PowerPlay transitioning from shared SMU helpers to per-generation transport logic.
