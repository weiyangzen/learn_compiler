# Research: sources/bpf-next/arch/powerpc/mm/book3s64/pgtable.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/pgtable.c`
Defines generic 64-bit Book3S page-table mechanics shared by hash and radix, but with many hash-sensitive branches. It exports `mmu_psize_defs`, manages PMD fragment allocation/free, provides huge PMD/PUD set/modify/invalidate helpers, wires `mmu_cleanup_all()`, memory-hotplug section mapping dispatch, partition-table management for POWER9+, page-table free callbacks, proc/debugfs reporting, `vm_get_page_prot()`, and `memremap_compat_align()`. Integration is broad across MMU mode backends, page-table-check, kexec, and hotplug; key study point is how generic helpers preserve correctness by clearing `_PAGE_PRESENT` before protection changes and by routing mode-specific flushes through radix/hash backends.
