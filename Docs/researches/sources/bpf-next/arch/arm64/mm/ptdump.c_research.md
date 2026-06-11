# Research: sources/bpf-next/arch/arm64/mm/ptdump.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/ptdump.c`
- Purpose: kernel page-table inspection and W+X/non-UXN auditing with `debugfs` output and internal walkers.
- Important symbols/config: `pte_bits[]`, `kernel_pg_levels[]`, `note_page*()`, `ptdump_walk()`, `ptdump_check_wx()`, and `ptdump_init()`. The static key `arm64_ptdump_lock_key` coordinates with page-table freeing in `mmu.c`.
- Dependencies/integration: uses generic `ptdump_walk_pgd()`, `seq_file`, and address markers covering linear map, KASAN, modules, vmalloc, vmemmap, PCI I/O, and fixmap. `ptdump_check_wx()` is a runtime hardening audit over `init_mm`.
- Risks/study notes: the walker coalesces adjacent regions by protection/level, so decoded output depends on both leaf type and protection bits. The static-key lock protocol matters because other code frees page-table pages concurrently.
