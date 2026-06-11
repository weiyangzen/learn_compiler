# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
- Purpose: VI-family MQD manager for compute, HIQ/DIQ, and SDMA queues; allocates, initializes, updates, checkpoints, restores, and exposes per-type `mqd_manager` vtables.
- Important symbols/configuration: `init_mqd`, `__update_mqd`, `load_mqd`, `update_cu_mask`, `get_wave_state`, `checkpoint_mqd`, `restore_mqd`, `mqd_manager_init_vi`; hardcoded VI defaults such as `header = 0xC0310800`, full-CU masks, `CP_MQD_CONTROL__PRIV_STATE__SHIFT`, AQL `cp_hqd_iq_rptr = 1`, and CWSR fields gated by `mm->dev->kfd->cwsr_enabled`.
- Dependencies: VI-specific struct/register headers (`vi_structs.h`, `gfx_8_0_*`, `oss_3_0_*`), core KFD types from `kfd_priv.h`, external helpers like `kfd_gtt_sa_allocate`, `kfd_free_mqd_cp`, `kfd_load_mqd_sdma`, `kfd_destroy_mqd_*`, `mqd_symmetrically_map_cu_mask`, and `kfd2kgd->hqd_load`.
- Integration role: translates generic `queue_properties` into hardware MQD layout, then installs the correct function table into `struct mqd_manager` for the DQM/HWS path.
- Risks: bitfield programming is register-layout-sensitive; EOP size is manually clamped because HW “does not clamp this field correctly”; restore paths only patch doorbell state and mark queues inactive, so replay correctness depends on surrounding restore flow; VI compute checkpoint intentionally omits copying control stack to userspace.
- Study notes: compare `update_mqd` vs `update_mqd_hiq` vs `update_mqd_sdma`, and note that HIQ/DIQ reuse compute MQD layout with privilege/KMD bits added in `init_mqd_hiq`.
