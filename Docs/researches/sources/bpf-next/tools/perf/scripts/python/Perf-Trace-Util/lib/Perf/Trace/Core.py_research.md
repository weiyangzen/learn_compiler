# Research: sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Core.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Core.py`
- Purpose: pure-Python formatting and metadata helpers for perf trace scripts.
- Important symbols: nested-defaultdict `autodict`, field-definition helpers, `flag_str`, `symbol_str`, `trace_flag_str`, `taskState`, `EventHeaders`.
- Dependencies: only Python stdlib `collections`.
- Integration role: shared convenience layer for Python scripts parallel to Perl `Core.pm`.
- Risks: global mutable registries accumulate definitions; `trace_flags` iteration uses dict order rather than explicit numeric sort.
- Study notes: `EventHeaders` packages common perf-script header fields and timestamp formatting for downstream scripts.
