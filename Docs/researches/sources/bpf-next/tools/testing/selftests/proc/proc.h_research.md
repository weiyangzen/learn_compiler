# Research: sources/bpf-next/tools/testing/selftests/proc/proc.h

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc.h`
- Purpose: tiny utility header shared by proc selftests.
- Important symbols: raw `sys_getpid()`, `sys_gettid()`, `streq()`, strict decimal parser `xstrtoull()`, and `xreaddir()` that asserts `readdir()` either succeeds or hits clean EOF.
- Dependencies/integration: wraps libc + raw syscalls for callers that want direct kernel behavior.
- Risks/study notes: `xstrtoull()` only accepts non-negative decimal and aborts on unexpected input; this keeps tests simple but inflexible.
