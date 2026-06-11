# Research: sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation_rules.json

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation_rules.json`
- Purpose: declarative rule set for metric validation.
- Important symbols/config: contains a `SkipList` and `RelationshipRules` covering PMEM/DDR bandwidth sums, NUMA splits, CPI minimum, ratio bounds, topdown hierarchy sums, page-request totals, utilization ordering, LLC/L2 relationships, and frequency bounds.
- Dependencies/integration: consumed by `perf_metric_validation.py`.
- Risks/study notes: rule names directly encode expected metric semantic relationships; this file is the clearest place to study intended metric invariants.
