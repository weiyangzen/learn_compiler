# Research: sources/bpf-next/arch/arm64/mm/flush.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/flush.c`
Higher-level cache/I-cache synchronization around executable user mappings, ptrace writes, and PMEM flushing. Important exports are `sync_icache_aliases()`, `copy_to_user_page()`, `__sync_icache_dcache()`, `flush_dcache_folio/page()`, and PMEM helpers. Integration role is bridging generic MM/page modifications to architecture cache maintenance; the main subtlety is tracking `PG_dcache_clean` per folio rather than eagerly flushing every change.
