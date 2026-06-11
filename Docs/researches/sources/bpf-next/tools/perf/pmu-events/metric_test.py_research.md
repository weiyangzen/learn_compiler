# Research: sources/bpf-next/tools/perf/pmu-events/metric_test.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/metric_test.py`
- Purpose: unit tests for expression formatting, parsing, simplification, if/else rewriting, and metric substitution.
- Important symbols: `TestMetricExpressions` methods cover operator rendering, precedence, `ParsePerfJson`, `Select` translation, `ToPython`, `Simplify`, and `RewriteMetricsInTermsOfOthers`.
- Dependencies: Python `unittest` and the public API from `metric.py`.
- Integration role: regression net for the metric DSL; especially useful because parser behavior is regex/AST based.
- Risks: tests monkey-patch `Expression.__eq__` in one case and reset it to `None`, which is fragile; coverage is focused on happy-path parsing and simple simplifications, not malformed input or many event-validation cases.
- Study notes: good starting point for understanding intended syntax and serialization semantics.
