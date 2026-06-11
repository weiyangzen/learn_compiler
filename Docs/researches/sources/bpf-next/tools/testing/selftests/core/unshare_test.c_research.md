# Research: sources/bpf-next/tools/testing/selftests/core/unshare_test.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/core/unshare_test.c`
Purpose: regression test for `unshare(CLONE_FILES)` failing with `EMFILE` when a shared fd table exceeds restored `fs.nr_open`. Important symbols: single `TEST(unshare_EMFILE)` case that temporarily raises `/proc/sys/fs/nr_open`, raises `RLIMIT_NOFILE`, creates a high-numbered fd, clones with shared files, then restores `nr_open` and expects `unshare(CLONE_FILES)` to fail in the child. Dependencies: root or sufficient privilege to write `/proc/sys/fs/nr_open`, `clone3_selftests.h`, and kselftest harness. Integration role: covers a resource-limit error path rather than normal unshare behavior. Risks: mutates a global kernel tunable and restores it only along coded paths; no separate teardown guard if the process is externally interrupted. Study notes: the core condition is not simply “too many open fds” but “existing shared table exceeds current system maximum when copied.”
