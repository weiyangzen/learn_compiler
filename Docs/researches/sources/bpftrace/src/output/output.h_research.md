# Research: sources/bpftrace/src/output/output.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/output.h`
- Purpose: core output-domain model and abstract output interface.
- Important symbols: `Primitive` variant for atomic/composite/orderable values; `Value` variant for higher-level aggregations (`Histogram`, `OrderedMap`, `Stats`, `TimeSeries`); abstract `Output` virtual API.
- Dependencies: `required_resources.h` for `RuntimeErrorInfo`, chrono, variant, string/vector.
- Integration role: shared contract between runtime event producers and text/JSON/auxiliary output sinks.
- Risks: `Primitive::Variant` mixes semantic and display-oriented types (`Symbolic`, `Timestamp`, `Duration`), so backends must preserve agreed formatting behavior manually.
- Study notes: `Value::Stats` is a tagging wrapper that changes output encoding rather than underlying payload structure.
