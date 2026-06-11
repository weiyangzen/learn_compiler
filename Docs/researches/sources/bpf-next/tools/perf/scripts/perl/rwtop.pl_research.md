# Research: sources/bpf-next/tools/perf/scripts/perl/rwtop.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/rwtop.pl`
- Purpose: periodically displays top read/write activity by PID, refreshing on `SIGALRM`.
- Important symbols: `trace_begin` installs signal handler, `print_check`, `set_print_pending`, `print_totals`, per-syscall handlers, `%reads/%writes`.
- Dependencies: Perl tracing utility libs and `POSIX` signal APIs.
- Integration role: live top-style variant of the read/write aggregation scripts.
- Risks: signal-driven shared-state updates can be fragile; global hashes are cleared after each print, so counts are interval-local; no explicit shutdown handling beyond `trace_end`.
- Study notes: demonstrates using perf script hooks with periodic terminal redraws.
