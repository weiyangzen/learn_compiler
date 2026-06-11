# Research: sources/bpf-next/tools/perf/tests/shell/stat_metrics_values.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_metrics_values.sh`
Wrapper around Python metric-value validation rules for Intel CPU types. It sources `setup_python.sh`, skips non-Intel systems, points at `lib/perf_metric_validation.py` and its JSON rules, creates a temp output dir, iterates `/sys/bus/event_source/devices/cpu_*`, and runs validation per cputype using `perf bench futex hash -r 2 -s` as workload. Dependencies are the Python validator/rules file and Intel-specific metric expectations. Integration role is higher-level semantic validation of metric values, not just parser success. Risk: script deletes the temp dir inside the loop, so only the last iteration’s state survives if reused.
