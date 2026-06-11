# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/memory.json`
Broad Zen 2 memory/load-store catalog, expanding significantly beyond Zen 1. Important symbols include store-to-load interlock (`ls_bad_status2.stli_other`), richer lock outcomes, CLFLUSH/CPUID/SMI/interrupt/RDTSC counts, DC fills by source (`ls_refills_from_sys.*`, `ls_sw_pf_dc_fill.*`, `ls_hw_pf_dc_fill.*`), DTLB/tablewalker families, prefetch dispatch/ineffectiveness, and `ls_tlb_flush`. It integrates into recommended cache/TLB metrics and provides detailed source attribution for memory fills. Risks: many families are semantically close but source-specific (demand vs SW prefetch vs HW prefetch), making incorrect aggregation easy; some descriptions explicitly distinguish home-node local/remote. Study notes: this is the richest AMD memory file in the set and worth studying as the source-of-truth for Zen 2 load/store hierarchy terminology.
