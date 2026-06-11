# Research: sources/bpf-next/tools/perf/tests/shell/lib/probe.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/probe.sh`
- Purpose: tiny feature-detection helpers for probe/trace command availability.
- Important symbols/config: `skip_if_no_perf_probe()` and `skip_if_no_perf_trace()` look for “is not a perf-command” / “trace command not available”.
- Dependencies/integration: sourced by higher-level probe-related tests.
- Risks/study notes: pure gating logic.
