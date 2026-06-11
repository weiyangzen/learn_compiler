# Research: sources/bpf-next/tools/perf/pmu-events/common_metrics.py

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/common_metrics.py`
- Purpose: shared metric-definition helpers, currently providing a privilege-level cycle breakdown.
- Important symbols/config: `Cycles()` constructs three filtered `Event` objects, `cpu\\-cycles:kHh`, `cpu\\-cycles:G`, and `cpu\\-cycles:uH`, sums them into `cyc`, and returns a `MetricGroup("lpm_cycles", [...])` with metrics `lpm_cycles_total`, `lpm_cycles_user`, `lpm_cycles_kernel`, and `lpm_cycles_guest`. Ratios use `d_ratio`.
- Dependencies/integration role: depends on the local `metric` DSL types `Event`, `Metric`, and `MetricGroup`, and is imported by `arm64_metrics.py` for JSON emission.
- Risks: correctness hinges on perf event-modifier syntax and the escaped event name string. The guest-cycle interpretation is encoded only by the modifier usage and description text; any misunderstanding there would propagate into generated metrics.
- Study notes: this file shows the abstraction layer above raw PMU events: metrics are expressions over events with names, descriptions, units, and group descriptions, suitable for auto-generation rather than hand-written JSON.
