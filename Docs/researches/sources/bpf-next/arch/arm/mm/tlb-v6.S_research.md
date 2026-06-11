# Research: sources/bpf-next/arch/arm/mm/tlb-v6.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-v6.S`
Purpose: ARMv6 TLB invalidation for Harvard-style split I/D TLBs with ASID-aware user invalidation. Important symbols: `v6wbi_flush_user_tlb_range`, `v6wbi_flush_kern_tlb_range`; builds MVA+ASID values using `mmid`/`asid` helpers and uses cp15 `c8` invalidation ops plus barriers. Dependencies/integration: depends on `proc-macros.S` context extraction helpers and plugs into `v6wbi_tlb_fns`. Risks/study notes: comments note assumption that single-entry invalidation affects both TLBs; that architectural assumption is central.
