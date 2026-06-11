# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_64k.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_64k.c`
Handles both 4K-subpage hashing inside 64K Linux pages and native 64K HPTE insertion. Key pieces are `hpte_soft_invalid()`, `__rpte_sub_valid()`, `__hash_page_4K()` with `H_PAGE_COMBO` and per-subpage hidx management, and `__hash_page_64K()` for full-page hashing; the 4K path can invalidate a prior 64K HPTE, track per-subpage slots in `real_pte_t`, and cope with `H_PAGE_4K_PFN`. Integration is heavy with slot-encoding helpers and `mmu_hash_ops`; the most important risk is the dual representation (`COMBO` vs non-`COMBO`) and the special “soft invalid” slot value that must not be preserved as a valid software hidx.
