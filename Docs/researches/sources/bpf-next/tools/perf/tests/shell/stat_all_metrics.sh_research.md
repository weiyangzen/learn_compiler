# Research: sources/bpf-next/tools/perf/tests/shell/stat_all_metrics.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_all_metrics.sh`
Similar inventory sweep for individual metrics rather than groups. It tests each metric, requires that successful output actually prints the metric name prefix, classifies multiple failure strings (`Cannot resolve IDs`, `<not supported>`, permissions, `<not counted>`, `FP_ARITH`, `PMM`), and retries failures with a longer `perf bench internals synthesize` workload. Dependencies are metric definitions and a range of hardware event availability. Integration role is exhaustive coverage of metric expression viability. Risks/study notes: result handling is complex but still string-driven; “Default” metrics get more lenient treatment.
