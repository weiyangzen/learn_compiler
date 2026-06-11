# Research: sources/bpf-next/tools/perf/scripts/perl/failed-syscalls.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/failed-syscalls.pl`
- Purpose: aggregates failed syscall exits by command name.
- Important symbols: handlers `raw_syscalls::sys_exit` and alias `syscalls::sys_exit`, `%failed_syscalls`, optional `$for_comm` filter.
- Dependencies: Perl tracing utility libs and syscall trace events.
- Integration role: simple reporting script showing event-handler aggregation patterns.
- Risks: counts only negative returns, not errno categorization; `raw_syscalls` and `syscalls` duplication depends on tracepoint naming available in the trace.
- Study notes: compact example of sharing logic across alternate event namespaces.
