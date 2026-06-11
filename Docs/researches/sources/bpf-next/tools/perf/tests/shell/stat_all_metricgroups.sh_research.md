# Research: sources/bpf-next/tools/perf/tests/shell/stat_all_metricgroups.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_all_metricgroups.sh`
Enumerates every metric group from `perf list --raw-dump metricgroups` and runs `perf stat -M` on each. It adapts system-wide use based on `perf_event_paranoid`, tracks skip/fail states, and special-cases `Default2/3/4` failures as ignorable legacy noise. Dependencies are metric-group definitions and a very short `sleep 0.01` workload. Integration role is broad inventory validation for group definitions. Risk: it is noisy and environment-sensitive, but intentionally classifies many errors into skip/ignore buckets.
