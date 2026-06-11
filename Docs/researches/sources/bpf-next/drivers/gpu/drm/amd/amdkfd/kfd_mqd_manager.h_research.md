# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.h

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.h`
- Purpose: defines the `mqd_manager` vtable, supporting structs, and shared prototypes/constants.
- Important symbols: `struct mqd_manager`, `struct mqd_user_context_save_area_header`, `KFD_MAX_NUM_SE`, `KFD_MAX_NUM_SH_PER_SE`.
- Dependencies: core KFD types from `kfd_priv.h`; optional `debugfs_show_mqd`.
- Integration role: base ABI between device queue management code and ASIC-specific MQD implementations.
- Risks: wide callback surface means partially populated managers are easy to misuse; several callbacks are optional and must be null-checked by callers.
- Study notes: header distinguishes checkpoint/restore, wave-state extraction, occupancy, and preemption-failure detection as separate concerns rather than one monolithic MQD API.
