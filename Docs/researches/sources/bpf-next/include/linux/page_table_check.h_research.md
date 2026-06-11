# Research: sources/bpf-next/include/linux/page_table_check.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_table_check.h`
- Optional runtime page-table integrity checker hooks.
- Important symbols/config: `page_table_check_disabled` static key, `page_table_check_ops`, and wrappers for alloc/free zeroing plus PTE/PMD/PUD clear/set checks. Real code exists only under `CONFIG_PAGE_TABLE_CHECK`.
- Dependencies/integration: integrates with MM page-table modification paths and `page_ext`-backed metadata.
- Risks/study notes: all wrappers short-circuit on a static key, so overhead is intended to be near-zero when disabled. Callers must use the range/set helpers consistently or the checker loses coverage.
