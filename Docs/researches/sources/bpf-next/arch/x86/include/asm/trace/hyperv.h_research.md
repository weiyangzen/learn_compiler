# Research: sources/bpf-next/arch/x86/include/asm/trace/hyperv.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/trace/hyperv.h`
Purpose: defines x86 Hyper-V tracepoints for TLB flushes, nested guest mapping flushes, and IPI sends. It is a tracing-only observability surface, not control logic.

Important symbols/configuration: guarded by `IS_ENABLED(CONFIG_HYPERV)`. Events include `hyperv_mmu_flush_tlb_multi`, `hyperv_nested_flush_guest_mapping`, `hyperv_nested_flush_guest_mapping_range`, `hyperv_send_ipi_mask`, and `hyperv_send_ipi_one`.

Dependencies/integration: uses `cpumask_weight(cpus)`, `struct flush_tlb_info`, and Hyper-V MMU/IPI call sites elsewhere. The generated trace system is named `hyperv`.

Risks/study notes: this header captures counts and address ranges, not full cpumasks or per-address details, so it is intentionally summary-level. As with all trace headers, include-path macros and the out-of-guard `define_trace.h` inclusion are build-critical.
