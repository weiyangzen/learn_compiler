# Research: sources/bpf-next/tools/testing/selftests/mm/process_madv.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/process_madv.c`
Purpose: harness tests for `process_madvise(2)` covering self-targeting, remote `MADV_COLLAPSE`, exited-process pidfds, bad pidfds, invalid `vlen`, and invalid flags. Important symbols are the `process_madvise` fixture, `sys_process_madvise()` syscall wrapper, and a child/pipe protocol in `remote_collapse` that exports a mapped address to the parent. Dependencies are `kselftest_harness.h`, `vm_util.h` (`read_pmd_pagesize`), pidfd helpers from `../pidfd/pidfd.h`, `__NR_process_madvise`, `__NR_pidfd_open`, and THP support for collapse verification. Study notes: the suite intentionally avoids deep content validation for remote collapse and mostly checks syscall contract and byte-count/error behavior.
