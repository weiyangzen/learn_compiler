# Research: sources/bpf-next/tools/perf/tests/shell/test_arm_coresight.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_arm_coresight.sh`
Extensive Arm CoreSight ETM test suite. It discovers available `cs_etm` PMUs and sink paths in sysfs, records user/system-wide/snapshot traces, validates branch and instruction samples with both `perf script` and `perf report`, and exercises sparse CPU-list handling plus multiple timestamp/per-thread/system-wide combinations. Dependencies are CoreSight hardware, sink topology in sysfs, `perf record/report/script`, and `taskset`. Integration role is broad hardware-feature coverage for ETM trace capture and synthesized samples. Risks/study notes: sysfs graph traversal is deep and output checks are presence-only; failures can stem from topology, PMU support, or decode.
