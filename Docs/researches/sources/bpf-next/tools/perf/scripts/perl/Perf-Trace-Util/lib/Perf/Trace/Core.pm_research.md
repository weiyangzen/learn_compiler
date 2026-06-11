# Research: sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Core.pm

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Core.pm`
- Purpose: pure-Perl utilities for formatting trace flags and symbolic/bitfield event fields.
- Important symbols: `%trace_flags`, `%flag_fields`, `%symbolic_fields`, `trace_flag_str`, `flag_str`, `define_*`, `dump_*`.
- Dependencies: none beyond Perl core.
- Integration role: shared helper library for human-readable formatting in Perl perf scripts.
- Risks: globals accumulate definitions process-wide; no validation for duplicate/conflicting field definitions.
- Study notes: mirrors the Python `Core.py` helpers closely, so the two scripting stacks are conceptually aligned.
