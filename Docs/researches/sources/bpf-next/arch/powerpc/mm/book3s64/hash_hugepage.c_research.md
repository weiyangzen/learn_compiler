# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_hugepage.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_hugepage.c`
Implements `__hash_page_thp()` for transparent huge pages on hash MMUs. It sets `H_PAGE_BUSY`, validates `H_PAGE_THP_HUGE`, computes subpage index and slot-array location, updates existing HPTEs when possible, or inserts new ones while recording slot state in the deposited HPTE slot array; 4K-base THP faults can invalidate old 64K-based mappings and zero slot metadata. Dependencies include `get_hpte_slot_array()`, `mark_hpte_slot_valid()`, `flush_hash_hugepage()`, and `mmu_hash_ops`; risk centers on PMD busy-bit ordering and correctness of deposited slot-array state across collapse/split transitions.
