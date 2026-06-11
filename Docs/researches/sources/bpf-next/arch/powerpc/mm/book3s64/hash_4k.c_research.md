# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_4k.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_4k.c`
Implements `__hash_page_4K()` for hash-MMU faults on 4K pages. It atomically sets `H_PAGE_BUSY`, validates permissions with `check_pte_access()`, computes `rflags` via `htab_convert_pte_flags()`, tries `hpte_updatepp()` when `H_PAGE_HASHPTE` is already set, otherwise inserts into primary/secondary HPT groups with retry-and-evict logic, and finally stores slot metadata back into the PTE. Integration is through `mmu_hash_ops`, `pte_set_hidx()`, lazy icache handling, and stress hooks; main risks are busy-bit deadlocks, hypervisor `-2` insert failures, and stale `_PAGE_HPTEFLAGS` if update/insert paths diverge.
