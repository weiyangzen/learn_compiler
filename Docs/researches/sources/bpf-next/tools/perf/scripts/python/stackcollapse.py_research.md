# Research: sources/bpf-next/tools/perf/scripts/python/stackcollapse.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/stackcollapse.py`
- Purpose: emits folded stacks (`comm;frame;frame count`) suitable for flame graph tooling.
- Important symbols/config: `OptionParser` flags control whether to include comm/pid/tid, annotate kernel frames, and normalize Java names; `lines` is the final count map.
- Dependencies/integration: consumes generic perf `process_event(param_dict)` dictionaries, especially `callchain`, `symbol`, `dso`, `comm`, and `sample`.
- Risks/study notes: output semantics depend on perf’s callchain ordering and symbol resolution; Java cleanup is intentionally heuristic; good reference for how perf Python scripts consume raw `param_dict` without per-event callbacks.
