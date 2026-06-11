# Research: sources/bpf-next/tools/perf/pmu-events/amd_metrics.py

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/amd_metrics.py`
Python generator for AMD perf metric JSON: it loads model-specific event tables with `LoadEvents()`, builds nested `MetricGroup` trees (`AmdBr`, `AmdDtlb`, `AmdItlb`, `AmdLdSt`, `Rapl`, `UncoreL3`, etc.), then emits either full metrics or metric-group descriptions through `JsonEncodeMetric*`. Key dependencies are `common_metrics.Cycles` and the `metric` DSL (`Event`, `Metric`, `Select`, `max`, `d_ratio`); risks visible here are model parsing via `_args.model[6:]`, heavy `_zen_model` gating, arithmetic involving `0`/`None` sentinels, and at least one naming oddity (`Fused()` returns group name `lpm_br_cond`, likely inconsistent with `lpm_br_fused` metrics).
