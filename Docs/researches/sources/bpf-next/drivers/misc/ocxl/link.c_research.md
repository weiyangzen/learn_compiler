# Research: sources/bpf-next/drivers/misc/ocxl/link.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/link.c`
- Purpose: owns OpenCAPI link lifecycle, Shared Process Area (SPA) allocation, PASID/process-element (PE) programming, translation-fault IRQ handling, and per-link IRQ allocation.
- Important symbols: `struct ocxl_link`, `struct spa`, `struct pe_data`; SPA config bit macros (`SPA_CFG_*`), PE validity bit `SPA_PE_VALID`; exported API `ocxl_link_setup/release/add_pe/update_pe/remove_pe/irq_alloc/free_irq`.
- Dependencies: powerpc/OpenCAPI platform hooks (`pnv_ocxl_*`, `xive_native_*`, `copro_handle_mm_fault`, `hash_page_mm`), MMU notifier API, radix tree/RCU/workqueue infrastructure, tracepoints from `trace.h`.
- Integration role: this is the core hardware-facing link manager used by higher OCXL AFU/context code; it binds Linux `mm_struct`s to hardware PASIDs and keeps nest MMU/TLB state synchronized.
- Risks: single shared `spa->xsl_fault` work item means only one in-flight translation fault is modeled at a time; correctness depends on hardware serializing faults. `ocxl_link_remove_pe()` assumes AFU quiesced and intentionally does not flush the bottom half. Barrier placement (`mb()`) is critical before cache invalidation / hardware visibility.
- Study notes: follow fault flow `xsl_fault_handler()` -> `xsl_fault_handler_bh()` -> `copro_handle_mm_fault()`/`ack_irq()`. Also study user-vs-kernel context split in `calculate_cfg_state()` and MMU notifier invalidation in `arch_invalidate_secondary_tlbs()`.
