# Research: sources/bpf-next/tools/testing/selftests/mm/soft-dirty.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/soft-dirty.c`
Purpose: targeted selftest for soft-dirty tracking on normal pages, reused VMAs, THP, `mprotect`, and VMA merges. Important routines are `test_simple()`, `test_vma_reuse()`, `test_hugepage()`, `test_mprotect()`, and `test_merge()`, all using `clear_softdirty()` and `pagemap_is_softdirty()` from `vm_util.h`. Dependencies are `kselftest.h`, `vm_util.h`, `thp_settings.h`, `/proc/self/pagemap`, and THP detection helpers. Risks/study notes: the file documents several intended soft-dirty invariants clearly, but `test_mprotect()` checks `if (!map)` after `mmap()` instead of `MAP_FAILED`, so failure detection there is technically incorrect.
