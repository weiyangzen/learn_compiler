# Research: sources/bpf-next/tools/testing/selftests/mm/prctl_thp_disable.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/prctl_thp_disable.c`
Purpose: harness tests for `prctl(PR_GET/SET_THP_DISABLE)` semantics under multiple global THP policies and fork inheritance. Key logic is `test_mmap_thp()` to create aligned THP candidates and probe whether they collapse, plus paired fixture families for “disable completely” and “disable except advised” modes across `THP_NEVER`, `THP_MADVISE`, and `THP_ALWAYS` variants. Dependencies are `kselftest_harness.h`, `thp_settings.h`, `vm_util.h` (`check_huge_anon`, `read_pmd_pagesize`), `prctl`, and THP sysfs state management. Study notes: this file is a good map of intended precedence between per-process prctl state, `MADV_HUGEPAGE`/`MADV_COLLAPSE`, and global THP policy.
