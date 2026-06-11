# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v12_1.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v12_1.c`
- Purpose: GFX12.1 interrupt handler variant with node-aware filtering and newer poison-consumption flow. Exports `event_interrupt_class_v12_1`.
- Important symbols: `kfd_irq_is_from_node`, `event_interrupt_poison_consumption_v12_1`, `RAS_EVENT_LOG`, `amdgpu_amdkfd_ras_pasid_poison_consumption_handler`.
- Dependencies: extends the v11-style logic with `amdgpu_ras_mgr.h` and node/XCC-aware routing via IH `NODEID`.
- Integration role: ensures interrupts belong to this node before KFD processing, then routes CP/SDMA/SQ/VM-fault/fence events into debugger, SMI, poison, or event-signaling paths.
- Risks: same likely logging decode issue in `print_sq_intr_info_error` (`context_id0` used with `...CTXID1` fields); CP end-of-pipe uses `kfd_signal_event_interrupt(..., false)` while older files pass `true`, so semantics differ and deserve cross-checking.
- Study notes: unlike v11, VM-fault clients are explicitly `VMC` and `UTCL2` only; PASID absence is escalated with `WARN_ONCE`, making missing PASID an explicit bug condition.
