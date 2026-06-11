# Research: sources/bpf-next/include/trace/events/mmap.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mmap.h`
- Purpose: traces VM area search decisions and `exit_mmap()` teardown.
- Important symbols: `vm_unmapped_area` logs constraints and either returned address or error via `IS_ERR_VALUE`; `exit_mmap` records the `mm` pointer and its `maple_tree`.
- Dependencies/integration: depends on `struct vm_unmapped_area_info`, `current->mm`, and `mm->mm_mt`. Risk/study note: `vm_unmapped_area` is allocator-policy focused, not a full VMA mutation log.
