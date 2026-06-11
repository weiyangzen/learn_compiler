# Research: sources/bpf-next/tools/perf/scripts/python/compaction-times.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/compaction-times.py`
- Purpose: analyzes compaction trace events, aggregating durations and migration/isolation stats globally and optionally per process.
- Important symbols: option enums `popt`/`topt`, filter classes, `pair`, `cnode`, `chead`, trace handlers for `mm_compaction_*`, CLI parsing in module scope.
- Dependencies: stdlib `os`, `sys`, `re`, `signal`; perf script tracepoint callback naming.
- Integration role: nontrivial analysis script showing stateful begin/increment/end correlation plus ad hoc CLI filtering.
- Risks: module-level CLI parsing and globals make reuse hard; error paths print to stderr but keep going; `chead.__add__` references `self.ns` though instances store `self.val`, suggesting dead/broken code; pending-state assumptions can be violated by missing start/end events.
- Study notes: `chead` is the main accumulator abstraction; reading it first clarifies how per-pid and total views are derived.
