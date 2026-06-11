# Research: sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Util.pm

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Util.pm`
- Purpose: small Perl utility library for time conversion, averaging, and terminal clearing.
- Important symbols: `avg`, `nsecs`, `nsecs_secs`, `nsecs_nsecs`, `nsecs_str`, `clear_term`.
- Dependencies: none beyond Perl core.
- Integration role: shared support code for Perl perf example/report scripts.
- Risks: `avg` has no divide-by-zero guard; `nsecs_str` exists but is not exported despite related helpers being exported.
- Study notes: intentionally minimal, providing the numeric glue used repeatedly in example scripts.
