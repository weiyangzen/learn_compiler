# Research: sources/bpf-next/arch/arm64/include/asm/tlbbatch.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/tlbbatch.h`
Purpose: per-batch arch state for deferred TLB shootdown. Today it only conditionally carries a `cpumask` used by erratum `4193714` SME DVMSync handling. Integration: paired with `arch_tlbbatch_*` in `tlbflush.h`.
