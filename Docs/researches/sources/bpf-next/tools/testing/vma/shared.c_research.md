# Research: sources/bpf-next/tools/testing/vma/shared.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/shared.c`
Purpose: userspace support code for VMA tests, managing dummy globals, VMA allocation/linking helpers, cleanup, and test-visible side effects. Important symbols: `fail_prealloc`, `mmap_min_addr`, `stack_guard_gap`, `alloc_vma()`, `alloc_and_link_vma()`, `cleanup_mm()`, `vma_write_started()`, `dummy_anon_vma`, and `get_current()/rlimit()`. Dependencies/integration: uses `vm_area_alloc/free` and tree helpers from imported kernel code plus harness types from `shared.h`. Risks/study notes: write-detection relies on the custom `vm_lock_seq` convention from `custom.h`; `cleanup_mm()` destroys the maple tree and resets dummy anon_vma state, so many tests likely depend on it for isolation.
