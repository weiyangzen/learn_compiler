# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v10.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v10.c`
- Purpose: GFX10-specific KFD interrupt classifier/worker for CP, SQ, SDMA, VM fault, and fence events. It exports `event_interrupt_class_v10`.
- Important symbols: SQ interrupt bitfield enums/macros, debug trap extractors (`KFD_DEBUG_DOORBELL_ID`, `KFD_DEBUG_TRAP_CODE`, `KFD_DEBUG_CP_BAD_OP_ECODE`), `event_interrupt_isr_v10`, `event_interrupt_wq_v10`.
- Dependencies: relies on IH-entry decode macros from `soc15_int.h`, event/debug helpers from `kfd_events.h`/`kfd_debug.h`, and queue-manager state on `kfd_node`.
- Integration role: ISR stage filters only KFD-relevant VMIDs/clients/sources and queues interesting entries; WQ stage converts them into KFD event signals, debugger notifications, VM-fault exceptions, or process-close fence draining.
- Risks: VM-fault path populates `prot_valid/read/write` but never sets `info.prot_exec`, so `NoExecute` is effectively always clear here; client/source allowlists are hard-coded and easy to drift as hardware IDs evolve.
- Study notes: GFX10 SQ encoding moved to `{context_id1[7:6], context_id0[...]}` and uses 23-bit signal payloads; poison-consumption handling is not present yet, unlike later generations.
