# Research: sources/bpf-next/arch/arm/mm/tlb-v7.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-v7.S`
Purpose: ARMv7 TLB invalidation for user/kernel ranges with SMP/shareable variants and erratum handling. Important symbols: `v7wbi_flush_user_tlb_range`, `v7wbi_flush_kern_tlb_range`; uses `dsb ish`, ASID-tagged MVA construction, and alternate encodings for `CONFIG_ARM_ERRATA_720789`. Dependencies/integration: used by `v7wbi_tlb_fns`, with `ALT_SMP`/`ALT_UP` patching from assembly alternatives. Risks/study notes: barrier scope and exact invalidation opcode differ between SMP and UP, so this is sensitive to runtime patching correctness.
