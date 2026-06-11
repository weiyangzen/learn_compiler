# Research: sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation.py

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation.py`
- Purpose: framework for collecting perf metrics and validating them against value bounds and inter-metric relationships.
- Important symbols/config: `Validator` gathers metrics via `perf stat -j -M`, converts results, generates rules from `perf list -j --details metrics` plus the companion JSON rules file, and applies positive-value, single-metric, and formula-based relationship tests with retry logic for some failures.
- Dependencies/integration: paired with `perf_metric_validation_rules.json`; uses subprocess calls to `perf`, JSON parsing, and optional debug dumps.
- Risks/study notes: heavily environment-dependent and metric-name-sensitive. It is as much a metric-collection harness as a validator.
