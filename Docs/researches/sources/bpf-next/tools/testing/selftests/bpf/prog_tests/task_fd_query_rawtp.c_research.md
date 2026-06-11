# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_fd_query_rawtp.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_fd_query_rawtp.c`
- Purpose: validates `bpf_task_fd_query()` for raw tracepoint fds.
- Important symbols: loads `test_get_stack_rawtp.bpf.o`, attaches to raw tracepoint `sys_enter`, then queries name/type with normal, zero-length, null-buffer, and undersized-buffer cases.
- Dependencies: raw libbpf object loading, `bpf_raw_tracepoint_open()`, `bpf_task_fd_query()`.
- Integration role: ABI-focused userspace test for fd introspection APIs rather than program behavior.
- Risks/study notes: the final “smaller buffer” case expects truncated `buf == "sy"` and `errno == ENOSPC`; no explicit close of `efd`, so object close is the only cleanup visible.
