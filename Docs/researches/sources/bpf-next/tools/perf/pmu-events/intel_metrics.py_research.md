# Research: sources/bpf-next/tools/perf/pmu-events/intel_metrics.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/intel_metrics.py`
- Purpose: generates Intel perf metric JSON for one model by composing `Metric`/`MetricGroup` objects and printing either metric payloads or metric-group descriptions.
- Important symbols: `Idle`, `Rapl`, `Smi`, `Tsx`, `IntelBr`, `IntelCtxSw`, `IntelFpu`, `IntelIlp`, `IntelL2`, `IntelMissLat`, `IntelMlp`, `IntelPorts`, `IntelSwpf`, `IntelLdSt`, and several uncore groups; `main()` loads model events and emits JSON.
- Dependencies: heavy use of `metric.py` expression DSL (`Event`, `Select`, `d_ratio`, `MetricConstraint`, `MetricRef`, `JsonEncodeMetric*`) plus `common_metrics.Cycles`; runtime event validation depends on `LoadEvents`.
- Integration role: this is the model-specific metric authoring layer sitting above raw PMU JSON event definitions and below `jevents.py`/perf’s compiled metric tables.
- Risks: visible name mismatches/typos likely break some paths (`args.model` and `args` used instead of `_args`, `DC_WB_U`/`DC_WB_D` referenced before definition inside `IntelL2`, repeated metric names like `lpm_l2_rd_hits`, some units look wrong such as `"100%"` on per-second request metrics); many broad `except:` blocks hide unsupported-event vs real-code failures.
- Study notes: read with `metric.py` open; most functions encode feature-detection by trying multiple event aliases and by wrapping formulas with `Select(has_event(...), ...)`.
