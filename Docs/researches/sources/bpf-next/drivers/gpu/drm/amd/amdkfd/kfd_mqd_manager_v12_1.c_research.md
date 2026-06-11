# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c`
- Purpose: GFX12.1 MQD manager with multi-XCC compute MQDs, metadata queue support, and custom CU-mask mapping.
- Important symbols: `mqd_symmetrically_map_cu_mask_v12_1`, `init_mqd_v12_1`, `update_mqd_v12_1`, `load_mqd_v12_1`, `destroy_mqd_v12_1`, `get_wave_state_v12_1`.
- Dependencies: GFX12.1 masks, DQM state (`current_logical_xcc_start`), XCC iteration macros, and generic queue callbacks.
- Integration role: emits one compute MQD per XCC for compute queues, manages per-XCC CWSR base addresses, and loads/destroys them across all physical instances.
- Risks: pointer arithmetic on `void *` for per-XCC MQD walking is compiler-extension-dependent but common in kernel C; `check_preemption_failed` is stubbed to `false`, so HIQ preemption diagnostics are weaker than older generations.
- Study notes: metadata queue enablement is gated by `metadata_queue_size == queue_size * 4`; PM4 queues target a specific XCC via `pm4_target_xcc_in_xcp`, while AQL queues distribute work with `compute_tg_chunk_size`.
