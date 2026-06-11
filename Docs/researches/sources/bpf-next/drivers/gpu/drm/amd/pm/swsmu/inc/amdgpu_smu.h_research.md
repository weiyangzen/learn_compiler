# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/amdgpu_smu.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/amdgpu_smu.h`
- Shared contract for the swSMU subsystem: it defines the generic context/state model (`smu_context`, table/DPM/power/temp subcontexts), the ASIC callback vtable (`struct pptable_funcs`), and externally visible helper APIs used by the generic C file and backend implementations.
- Important configuration/data symbols include `smu_table_context` and `smu_table` for DMA-transferred firmware tables, `smu_msg_ctl`/`smu_msg_args`/`smu_msg_ops` for mailbox protocol abstraction, `smu_user_dpm_profile` for persisted user overrides, and `smu_feature`/`smu_feature_cap` plus inline bitmap helpers for supported/allowed feature tracking.
- Dependencies tie this layer to DRM display PM interfaces (`dm_pp_interface.h`, `dm_pp_smu.h`), KGD PP, ACPI WBRF, firmware loading, and the generic AMDGPU device model; it is the main shared header bridging generic code and ASIC-specific PMFW interface code.
- Integration role is both API and ABI adapter: generic code calls backend hooks via `pptable_funcs`, backends consume enums/table IDs/mapping macros from here, and caches/helpers such as `smu_driver_table_is_valid()` and `smu_feature_list_*()` standardize behavior across ASIC families.
- Study notes: start with `smu_context`, then `pptable_funcs`, then the inline cache/feature helpers; risks are mostly silent no-op helper behavior on out-of-range bits, dynamic `feature_num` assumptions, and the large number of function-pointer contracts that must stay semantically aligned with backend PMFW implementations.
