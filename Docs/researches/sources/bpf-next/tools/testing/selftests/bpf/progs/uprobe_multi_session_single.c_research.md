# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_single.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_single.c`
Purpose: multiple consumers on the same single-function `uprobe.session` target. Important symbols: `uprobe_session_result[3]`, PID filter, `uprobe_multi_check()`, and three programs on `uprobe_multi_func_1`. Dependencies/integration: return value controls which consumers continue into return handling. Risks/study: only consumer index `1` should observe return behavior.
