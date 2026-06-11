# Research: sources/bpf-next/tools/perf/pmu-events/metric.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/metric.py`
- Purpose: defines the DSL for perf metric expressions, event validation, simplification, JSON encoding, and limited metric-expression rewriting.
- Important symbols: global event registries (`LoadEvents`, `CheckEvent`, `CheckEveryEvent`), expression classes (`Expression`, `Operator`, `Select`, `Function`, `Event`, `MetricRef`, `Constant`, `Literal`), `MetricConstraint`, `Metric`, `MetricGroup`, `ParsePerfJson`, `RewriteMetricsInTermsOfOthers`.
- Dependencies: `ast`, `decimal`, `json`, `os`, `re`; relies on event JSON directory contents to validate names and experimental markers.
- Integration role: shared core used both by metric authoring scripts such as `intel_metrics.py` and by `jevents.py` when parsing/serializing metric formulas.
- Risks: parser uses `eval` over AST-transformed input, mitigated by constrained rewriting but still security-sensitive; broad validation exceptions can make unsupported events fatal; `Function.Simplify` has a suspicious missing `return` for constant `d_ratio`; expression parsing relies on regex heuristics that may be brittle around uncommon tokens.
- Study notes: the most important design choice is representing formulas as structured trees so they can round-trip between Python, perf JSON, and generated C strings.
