# Research: sources/bpf-next/drivers/misc/ocxl/trace.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/trace.h`
- Purpose: defines OCXL tracepoints for MMU notifier activity, context add/remove, PASID termination, fault handling, and IRQ allocation/free/receive.
- Important symbols: `TRACE_EVENT`/`DECLARE_EVENT_CLASS` for `ocxl_mmu_notifier_range`, `ocxl_init_mmu_notifier`, `ocxl_context_add/remove`, `ocxl_fault/ocxl_fault_ack`, `ocxl_afu_irq_*`.
- Dependencies: Linux tracepoint macros; included by runtime OCXL code.
- Integration role: observability surface for diagnosing PASID lifecycle, translation faults, and interrupt allocation.
- Risks: trace arguments include raw SPA pointers and IDs; useful for debug but not stable ABI.
- Study notes: these names line up directly with calls in `link.c` and likely in unseen AFU IRQ code.
