# Research: sources/bpf-next/tools/perf/scripts/perl/rw-by-pid.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/rw-by-pid.pl`
- Purpose: reports read/write counts, bytes, and error tallies by PID.
- Important symbols: enter/exit handlers for read/write syscalls, `%reads`, `%writes`, sorted report generation, flattened error histogram arrays.
- Dependencies: Perl tracing utility libs and syscall tracepoints.
- Integration role: fuller example than `rw-by-file.pl`, combining enter and exit events to distinguish requested vs actual bytes and failures.
- Risks: nested hash fields are created lazily and can be sparse; error tables treat non-positive write return values as failures, including zero.
- Study notes: useful pattern for multi-stage state accumulation across paired enter/exit events.
