# Research: sources/bpf-next/arch/arm/mm/tlb-fa.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-fa.S`
Purpose: Faraday-specific TLB range invalidation for unified TLB cores with write buffer and BTB. Important symbols: `fa_flush_user_tlb_range`, `fa_flush_kern_tlb_range`; both align the range, drain the write buffer, invalidate entries, and finish with barriers/prefetch flush for kernel paths. Dependencies/integration: uses `proc-macros.S` helpers like `vma_vm_mm` and `act_mm`, and plugs into `fa_tlb_fns` from `tlb.c`. Risks/study notes: user flush is conditional on the active mm, so behavior is intentionally narrower than a global flush.
