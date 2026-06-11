# Research: sources/bpf-next/tools/perf/tests/shell/stat_all_pmu.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_all_pmu.sh`
Exhaustive sweep over PMU events from `perf list --raw-dump pmu`, excluding parameterized names containing `?`. It classifies outputs as supported, not supported, no-permission, or error, and retries with a synthetic benchmark when a supported event is not printed for `true`. Dependencies are PMU event inventory and `perf stat`. Integration role is broad smoke coverage that PMU-named events at least parse and report sanely. Risk is output-string dependency and long runtime on systems with many PMUs.
