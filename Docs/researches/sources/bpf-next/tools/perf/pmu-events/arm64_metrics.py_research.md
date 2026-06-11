# Research: sources/bpf-next/tools/perf/pmu-events/arm64_metrics.py

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arm64_metrics.py`
- Purpose: Python CLI that generates ARM64 perf metric JSON for a chosen vendor/model subtree.
- Important symbols/config: `main()`, nested `dir_path()` validator, argparse options `-metricgroups`, `vendor`, `model`, `events_path`, and the assembly of `directory = f"{_args.events_path}/arm64/{_args.vendor}/{_args.model}/"`. It imports `LoadEvents`, `MetricGroup`, `JsonEncodeMetric`, `JsonEncodeMetricGroupDescriptions`, and `Cycles`.
- Dependencies/integration role: this is generator-side tooling, not PMU data. It loads event definitions from disk, builds a top-level `MetricGroup("", [Cycles()])`, then prints either full metric JSON or metric-group description JSON depending on `-metricgroups`.
- Risks: there is little defensive handling beyond directory validation; bad vendor/model combinations fail downstream in `LoadEvents`. `_args` is global but only needed inside `main`, so the global state is unnecessary. Path assembly is manual string concatenation rather than `os.path.join`.
- Study notes: current scope is intentionally small. The only metric group emitted is `Cycles()`, so this script is a thin wrapper around shared metric-building helpers.
