# Research: sources/bpf-next/tools/testing/selftests/mm/test_vmalloc.sh

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/test_vmalloc.sh`
Purpose: wrapper for the `test_vmalloc` kernel module with smoke/performance/stress presets and manual parameter validation. Important logic is memory-sensitive tuning in `check_memory_requirement()` for `nr_pcpu_objects`, plus parameter presets such as `PERF_PARAM`, `SMOKE_PARAM`, and `STRESS_PARAM`. Dependencies are root, `modprobe`, `modinfo`, `CONFIG_TEST_VMALLOC=m`, `/proc/cpuinfo`, and `getconf _AVPHYS_PAGES`. Study notes: this is mostly orchestration, but the dynamic reduction of per-CPU object counts is important because it intentionally avoids OOM-driven false failures.
