# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall_executed.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_syscall_executed.c`
Purpose: unified hit counter for several user-probe attach styles. Important symbols: global `executed`, PID filter `pid`, and programs `BPF_UPROBE`, `BPF_URETPROBE`, `uprobe.multi`, `uretprobe.multi`, `uprobe.session`, `usdt`. Dependencies/integration: each program increments the same counter when current PID matches. Risks/study: isolates “was probe executed” from attach-style differences.
