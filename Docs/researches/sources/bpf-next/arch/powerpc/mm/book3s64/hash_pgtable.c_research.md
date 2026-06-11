# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_pgtable.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_pgtable.c`
Contains hash-MMU page-table support above raw HPTE ops. It handles bolted `vmemmap` mappings, kernel/ioremap page installation via `hash__map_kernel_page()`, THP PMD updates/flushes/deposited-pgtable management, hash-based RO/NX permission changes for strict-RWX kernels, and synchronized multi-CPU real-mode transitions when changing bolted mapping permissions under firmware/LPAR constraints. Dependencies span `htab_bolt_mapping()`, `flush_hash_table_pmd_range()`, deposited `pgtable_t` fragments, `stop_machine_cpuslocked()`, and THP helpers; study focus should be on the serialized collapse/flush logic, because it is explicitly guarding against low-level `hash_page` races that bypass higher-level mmap locking.
