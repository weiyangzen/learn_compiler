# Research: sources/bpf-next/arch/xtensa/mm/tlb.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/tlb.c`
- Purpose: local TLB flush/manipulation routines and optional TLB sanity checking.
- Key symbols/config: `local_flush_tlb_all/mm/range/page/kernel_range()` implement ASID-aware invalidation; range/page flushes temporarily switch `RASID` to the target ASID. Under `CONFIG_DEBUG_TLB_SANITY`, `check_tlb_sanity()` reads raw TLB entries and compares them against page tables and ASID expectations.
- Dependencies/integration: invoked locally and via SMP shootdown wrappers from `kernel/smp.c`; relies on Xtensa raw TLB read/write/invalidate primitives.
- Risks/study notes: flushing `mm == current->active_mm` by forcing ASID rollover instead of line-by-line invalidation is an important design choice. The debug checker is valuable because it encodes invariants around kernel vs user ASIDs and stale mappings.
