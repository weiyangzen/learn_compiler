# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session.c`
Purpose: session-uprobe behavior across wildcarded functions, including return-session pruning and sleepable user-copy validation. Important symbols: function-address globals, `uprobe_session_result[3]`, `uprobe_multi_check()`, `bpf_session_is_return()`, and `uprobe_sleepable()`. Dependencies/integration: uses `uprobe.session//proc/self/exe:...` and `.s` variant. Risks/study: return probes are intentionally continued only for one function address; session return value controls session propagation.
