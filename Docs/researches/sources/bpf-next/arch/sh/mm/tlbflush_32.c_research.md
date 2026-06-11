# Research: sources/bpf-next/arch/sh/mm/tlbflush_32.c

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sh/mm/tlbflush_32.c`
Purpose: SH32 local TLB invalidation primitives. Important symbols: `local_flush_tlb_page/range/kernel_range/mm()`, `__flush_tlb_global()`, `cpu_context()`, `cpu_asid()`, `activate_context()`, `MMU_NTLB_ENTRIES/4` threshold. Dependencies: per-CPU ASID/context state, interrupt masking, low-level `local_flush_tlb_one()` and `MMUCR`. Integration role: backing implementation for generic MM/TLB APIs, switching ASIDs when flushing non-current address spaces. Risks/study notes: range flushes fall back to context invalidation instead of per-entry invalidation when large; callers must tolerate lazy reactivation of contexts.
