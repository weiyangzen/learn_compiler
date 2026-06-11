# Research: sources/bpf-next/tools/perf/tests/shell/stat_bpf_counters_cgrp.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_bpf_counters_cgrp.sh`
Tests combined `--bpf-counters --for-each-cgroup` system-wide stat mode. It probes support, chooses cgroups from common systemd slices or falls back to `/proc/self/cgroup`, then runs `perf stat -a ... -e cpu-clock -x, sleep 1` and fails if any `<not counted>` output appears. Dependencies are cgroup support, BPF counters, and system-wide counting. Integration role is smoke coverage for cgroup-partitioned BPF counting. Study note: it intentionally avoids value comparison because cgroup counts are CPU-wide.
