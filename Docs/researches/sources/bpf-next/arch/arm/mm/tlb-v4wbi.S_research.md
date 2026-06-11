# Research: sources/bpf-next/arch/arm/mm/tlb-v4wbi.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-v4wbi.S`
Purpose: ARMv4/v5 TLB invalidation for split I/D TLBs with write buffer and per-entry I-side invalidation. Important symbols: `v4wbi_flush_user_tlb_range`, `v4wbi_flush_kern_tlb_range`; executable VMAs invalidate both I and D entries page-by-page. Dependencies/integration: selected by `v4wbi_tlb_fns`, and also reused for Feroceon via `CONFIG_CPU_TLB_FEROCEON`. Risks/study notes: semantically close to v4wb but finer-grained on the I-side, so mixing the wrong table would change executable mapping maintenance.
