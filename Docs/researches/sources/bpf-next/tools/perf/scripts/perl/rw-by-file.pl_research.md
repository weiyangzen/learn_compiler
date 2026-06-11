# Research: sources/bpf-next/tools/perf/scripts/perl/rw-by-file.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/rw-by-file.pl`
- Purpose: summarizes read/write activity by file descriptor for one command.
- Important symbols: `sys_enter_read`, `sys_enter_write`, `%reads`, `%writes`, `trace_end`, `trace_unhandled`.
- Dependencies: Perl tracing utility libs; expects syscall-enter tracepoints and a command argument.
- Integration role: report script focused on per-fd request sizes/counts.
- Risks: tracks requested bytes on entry, not completed bytes on exit; file descriptors are numeric only, no path resolution; dies immediately if `comm` argument missing.
- Study notes: shows basic filtered aggregation keyed by handler arguments.
