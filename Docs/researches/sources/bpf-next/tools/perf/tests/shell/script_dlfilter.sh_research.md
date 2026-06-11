# Research: sources/bpf-next/tools/perf/tests/shell/script_dlfilter.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/script_dlfilter.sh`
Tests `perf script --dlfilter` with a runtime-built filter shared object. It writes C source implementing `filter_event`, compiles it against `include/perf/perf_dlfilter.h`, records `perf test -w thloop`, and verifies filtered script output contains `test_loop` while excluding other perf symbols. Dependencies are a working C compiler, the perf include tree, and dlfilter support in `perf script`. Integration role is ABI validation for the dlfilter plugin interface and runtime loading. Risk: filtering check is heuristic and symbol-name based.
