# Research: sources/bpf-next/tools/testing/selftests/mm/ksm_tests.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/ksm_tests.c`
- Purpose/integration: command-line KSM selftest covering merge, unmerge, zero-page behavior, NUMA cross-node policy, merge timing, hugepage-heavy timing, and COW break timing; it drives both `madvise(MADV_MERGEABLE)` and `prctl(PR_SET_MEMORY_MERGE)` modes while mutating `/sys/kernel/mm/ksm/*`.
- Key points: `struct ksm_sysfs`, `enum ksm_merge_type`, `ksm_merge_pages()`, `ksm_do_scan()`, `assert_ksm_pages_count()`, and the NUMA helpers are the core logic; dependencies are `kselftest.h`, `vm_util.h`, `thp_settings.h`, libnuma, `/proc/self/ksm_stat`, and KSM sysfs; risks/study notes: the repeated `|| ... ? 0 : ...` expressions in `ksm_save_def()`, `ksm_restore()`, and `main()` are precedence-sensitive and easy to misread, `allocate_memory()` checks `mmap()` against `NULL` instead of `MAP_FAILED`, several paths rely on GNU `void *` arithmetic, and the test globally rewrites KSM tunables so cleanup correctness matters.
