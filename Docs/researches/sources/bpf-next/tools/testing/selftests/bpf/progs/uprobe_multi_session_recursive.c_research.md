# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_recursive.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_recursive.c`
Purpose: session-cookie behavior under recursive session uprobes. Important symbols: `idx_entry`, `idx_return`, `test_uprobe_cookie_entry`, `test_uprobe_cookie_return`, and `check_cookie()`. Dependencies/integration: attached to a recursive user function; uses `bpf_session_cookie()` and `bpf_session_is_return()`. Risks/study: key point is per-recursion cookie stack handling and ordering of returns.
