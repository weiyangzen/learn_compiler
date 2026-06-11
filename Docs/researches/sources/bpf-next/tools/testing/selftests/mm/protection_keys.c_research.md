# Research: sources/bpf-next/tools/testing/selftests/mm/protection_keys.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/protection_keys.c`
Purpose: the main cross-architecture pkey stress/regression test binary, exercising allocation/free, permission toggling, user/kernel accesses, signal handling, execute-only mappings, ptrace interactions, and repeated randomized state changes. Key subsystems are the shadow-register model (`shadow_pkey_reg`), signal recovery in `signal_handler()`, randomized key allocation (`alloc_random_pkey()`), mapping allocators (`malloc_pkey_*()`), test record tracking, and the `pkey_tests[]` table driven by `run_tests_once()`. Dependencies are `pkey-helpers.h`, arch-specific headers, ptrace/XSAVE or arm64 regsets, hugetlb/THP facilities, tracing sysfs when enabled, and many Linux syscalls (`futex`, `vmsplice`, `ptrace`, `mprotect`, `pkey_*`). Risks/study notes: this file is the central behavioral spec for pkey support, but `record_pkey_malloc()` appears wrong because it breaks on `if (rec)` instead of checking for a free record, so record reuse logic is suspect and worth auditing.
