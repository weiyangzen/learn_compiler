# Research: sources/bpf-next/tools/perf/tests/shell/base_report/test_basic.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_report/test_basic.sh`
- Purpose: broad `perf report` CLI regression suite.
- Important symbols/config: checks help text, basic `--stdio` report content, `--show-nr-samples`, `--header-only`, timestamp preservation after tar/xz roundtrip, `--showcpuutilization`, `--pid`, nonexistent `--symbols`, `--symbol-filter`, latency-profile defaults, `--latency`, and `--parallelism`.
- Dependencies/integration: consumes `perf.data` and `perf.data.1` from `setup.sh`, shared regex helpers, and stderr whitelist files.
- Risks/study notes: heavily format-coupled. It is useful as a map of intended report surface area more than as a stable parsing interface.
