# Research: sources/bpf-next/arch/arm/kernel/smp_tlb.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/smp_tlb.c`
- Purpose: SMP-aware TLB and breakpoint flush broadcasting, including Cortex-A15 erratum 798181 workarounds.
- Important symbols/config: IPI helpers `ipi_flush_tlb_*`, public `flush_tlb_*()` and `flush_bp_all()`, erratum state via `erratum_a15_798181_handler` and `erratum_a15_798181_init()`.
- Dependencies: `on_each_cpu*` broadcast APIs, local TLB/BP flush helpers, uaccess enable/restore for user-range invalidations, CPU ID/revidr helpers.
- Integration role: routes MM/TLB maintenance either to local-only implementations or cross-CPU broadcasts depending on `tlb_ops_need_broadcast()`, then performs extra A15 workaround broadcasts as needed.
- Risks: erratum logic is complex and revision-specific; user-range flush IPIs temporarily enable uaccess; correctness depends on mm cpumasks.
- Study notes: the A15 workaround may require either full broadcast or partial local handling depending on MIDR/REVIDR ECO state.
