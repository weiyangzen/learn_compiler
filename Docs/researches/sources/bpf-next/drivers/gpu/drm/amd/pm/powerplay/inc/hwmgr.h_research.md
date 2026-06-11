# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/hwmgr.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/hwmgr.h`
- Purpose: main PowerPlay hardware-manager contract. It defines the generic `pp_hwmgr` state object plus the function-table interfaces that ASIC-specific SMU/HWMGR backends implement.
- Important symbols: `pp_smumgr_func`, `pp_hwmgr_func`, and `pp_table_func` are the core dispatch vtables; `pp_hwmgr` stores runtime state such as SMU/backend pointers, PP tables, thermal/fan state, power states, DPM mode, overdrive/power-limit data, workload policy, and delayed work.
- Data model: the header also defines many shared PP table/dependency layouts (`phm_clock_voltage_dependency_table`, `phm_dynamic_state_info`, `phm_ppt_v1/v2/v3_information`, TDP/CAC/fan structs). Many use trailing flexible arrays, so `count` fields are part of the ABI contract.
- Dependencies: directly includes `amd_powerplay.h`, `hardwaremanager.h`, `hwmgr_ppt.h`, `ppatomctrl.h`, `power_state.h`, `smu_helper.h`, and Linux `seq_file.h`; most callback signatures rely on types from those headers.
- Integration role: generic PM flow calls `hwmgr_early_init/sw_init/hw_init/...` and then uses the function tables for backend-specific behavior; ASIC entry points like `smu7_init_function_pointers`, `smu8_init_function_pointers`, `vega12_hwmgr_init`, `vega20_hwmgr_init` bind those tables.
- Risks: very large interface surface means callback omissions or signature drift are easy to introduce; many `void *` fields weaken type safety; several near-duplicate dependency-table structs can cause confusion; count/type mismatches on flexible-array payloads would corrupt firmware tables; the `workload_prority` typo is a stable field name and cannot be “fixed” casually.
