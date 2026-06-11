# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c`
- Purpose: GFX10 MQD manager implementation for compute and SDMA queues.
- Important symbols: `mqd_manager_init_v10`, `init_mqd`, `update_mqd`, `destroy_hiq_mqd`, `get_wave_state`, `update_mqd_sdma`.
- Dependencies: GFX10 register masks/offsets, AMDKFD KGD callbacks, shared MQD helpers.
- Integration role: translates queue properties into `v10_compute_mqd`/`v10_sdma_mqd` layout, including CWSR save-area programming and AQL-specific doorbell/rptr semantics.
- Risks: hardware limits are encoded manually, especially EOP sizing; HIQ destroy depends on doorbell offset extracted from MQD state, so stale MQDs would mis-unmap.
- Study notes: `get_wave_state` only returns header metadata because control stack lives in the user-visible context save area on GFX10; HIQ load uses `hiq_mqd_load` via KIQ instead of plain `hqd_load`.
