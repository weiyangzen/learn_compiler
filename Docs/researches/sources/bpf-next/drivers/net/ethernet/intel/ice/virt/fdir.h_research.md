# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.h`
- Purpose: declarations and small shared types for VF FDIR support.
- Important symbols: `enum ice_fdir_ctx_stat`, `struct ice_vf_fdir_ctx`, `struct ice_vf_fdir`, and public APIs for add/delete/init/exit/IRQ flush handling.
- Dependencies: relies on virtchnl opcodes, timers, descriptors, IDR/list/spinlock types, and `ICE_FLTR_PTYPE_MAX` / `ICE_FD_HW_SEG_MAX` constants from included driver headers.
- Integration role: captures the persistent per-VF FDIR state layout stored inside `struct ice_vf`.
- Risks: `ctx_irq` and `ctx_done` are only guarded by `ctx_lock`; callers must follow the intended ownership transitions closely.
- Study notes: the two-context design is important: one slot tracks the in-flight request, the other carries a completed IRQ/timeout event until the PF service task flushes it.
