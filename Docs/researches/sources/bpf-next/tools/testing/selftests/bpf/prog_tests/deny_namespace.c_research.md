# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/deny_namespace.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/deny_namespace.c`
- Purpose: tests a BPF policy that denies unprivileged user namespace creation. It first proves unprivileged creation succeeds without BPF, then attaches `test_deny_namespace` and verifies `create_user_ns()` succeeds with `CAP_SYS_ADMIN` but returns `EPERM` without it.
- Dependencies/integration: uses `cap_helpers.h`, `sched.h`, and `test_deny_namespace.skel.h`. Risks/study notes: capability flipping is process-local and must be restored; behavior is Linux-policy-sensitive and assumes `unshare(CLONE_NEWUSER)` is otherwise allowed.
