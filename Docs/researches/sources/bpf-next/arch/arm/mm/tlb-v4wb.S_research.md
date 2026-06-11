# Research: sources/bpf-next/arch/arm/mm/tlb-v4wb.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb-v4wb.S`
Purpose: ARMv4 TLB invalidation for split I/D TLB cores with a write buffer but no I-TLB entry granularity. Important symbols: `v4wb_flush_user_tlb_range`, `v4wb_flush_kern_tlb_range`; executable VMAs trigger full I-TLB invalidation while D-side invalidates per-page. Dependencies/integration: used by `v4wb_tlb_fns` and `VM_EXEC` flag inspection via `vma_vm_flags`. Risks/study notes: executable mappings are treated specially because I-TLB invalidation is coarser than D-TLB invalidation.
