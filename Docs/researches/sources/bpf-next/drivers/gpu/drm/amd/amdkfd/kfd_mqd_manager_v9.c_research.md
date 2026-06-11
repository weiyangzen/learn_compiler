# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- Purpose: GFX9 MQD manager, including special handling for CWSR layout bugs and multi-XCC 9.4.3/9.4.4/9.5.0 devices.
- Important symbols: `mqd_stride_v9`, `mqd_on_vram`, `allocate_mqd`, `init_mqd_v9_4_3`, `update_mqd_v9_4_3`, `hiq_load_mqd_kiq_v9_4_3`, `get_wave_state[_v9_4_3]`.
- Dependencies: GFX9/SDMA register masks, DQM XCC state, SR-IOV mode checks, AMDKFD kernel-memory allocation, and HDP flushes.
- Integration role: backs compute/HIQ/DIQ/SDMA queue creation for GFX9, including multi-XCC replication, CWSR control-stack co-location, checkpoint/restore, and per-XCC HIQ handling.
- Risks: this is one of the most complex MQD managers due to hardware bugs, VRAM-vs-GTT allocation choices, multi-XCC fanout, and SR-IOV doorbell mode; state divergence across XCC copies is an obvious failure mode.
- Study notes: when CWSR is enabled for compute queues, MQD allocation may include control stack immediately after the MQD page; for 9.4.3-family parts, both compute and HIQ queues are replicated per XCC and flushed through HDP when stored in VRAM.
