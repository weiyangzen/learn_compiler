# Research: sources/bpf-next/arch/arm/mm/tlb-v4.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-v4.S`
Purpose: ARMv4 TLB range invalidation for split I/D TLB cores without write buffer. Important symbols: `v4_flush_user_tlb_range`, internal `.v4_flush_kern_tlb_range`, and optional CFI wrapper/export alias for `v4_flush_kern_tlb_range`. Dependencies/integration: used by `v4_tlb_fns`; depends on current active mm matching the VMA’s mm before doing user invalidation. Risks/study notes: kernel aliasing around `.equ` versus wrapper exists only to satisfy CFI, so symbol-level tooling needs to respect that split.
