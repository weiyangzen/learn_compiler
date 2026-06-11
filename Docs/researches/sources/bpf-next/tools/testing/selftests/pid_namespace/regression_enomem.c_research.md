# Research: sources/bpf-next/tools/testing/selftests/pid_namespace/regression_enomem.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pid_namespace/regression_enomem.c`
Purpose: regression for historical PID namespace fork error handling, specifically expecting `ENOMEM` on the second fork in a fresh PID namespace. Important symbols: single `TEST(regression_enomem)` with optional `CLONE_NEWUSER`, `unshare(CLONE_NEWPID)`, first successful child, then second failing `fork()`. Dependencies/integration: uses `wait_for_pid()` from `pidfd.h` and directly encodes commit-linked kernel bug expectations in comments. Risks/study notes: minimal but very kernel-version-sensitive; it is asserting a specific errno, not just failure.
