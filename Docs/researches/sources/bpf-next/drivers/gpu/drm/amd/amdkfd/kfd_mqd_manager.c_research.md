# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.c`
- Purpose: common MQD-manager helpers shared across ASIC-specific MQD implementations.
- Important symbols: `pipe_priority_map`, `allocate_hiq_mqd`, `allocate_sdma_mqd`, `mqd_symmetrically_map_cu_mask`, `kfd_hiq_load_mqd_kiq`, `kfd_destroy_mqd_cp`, `kfd_load_mqd_sdma`, `kfd_mqd_stride`.
- Dependencies: generic KFD/AMDGPU queue-management interfaces and CU topology data from `adev->gfx`.
- Integration role: provides reusable allocation, occupancy, load/destroy wrappers, CU-mask mapping, and stride calculation used by per-generation MQD managers.
- Risks: `mqd_symmetrically_map_cu_mask` is topology-sensitive and full of generation-specific assumptions; incorrect `cu_mask_count` or topology bounds can silently yield hung queues.
- Study notes: `kfd_mqd_stride` aligns MQDs on GFX11+; HIQ/SDMA MQDs are suballocated from a shared `hiq_sdma_mqd` region rather than independently allocated.
