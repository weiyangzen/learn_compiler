# Research: sources/bpf-next/tools/perf/tests/shell/script.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/script.sh`
Mixed suite for `perf script` Python-export mode and the `parallel-perf.py` helper. `test_db` generates a temporary Python export script that defines `sample_table` and `call_path_table`, records a callgraph, and runs `perf script -s`; `test_parallel_perf` invokes the repository’s `scripts/python/parallel-perf.py` in normal and `--per-cpu` modes. Dependencies are Python scripting support in perf, a local Python 3, and the repository script path. Integration role is coverage of scripting callbacks and parallel post-processing tooling. Study note: the generated `call_path_table` print string is visibly malformed but the test only checks command success, not exact callback output.
