# Research: sources/bpf-next/tools/perf/tests/shell/test_perf_data_converter_ctf.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_perf_data_converter_ctf.sh`
Smoke test for `perf data convert --to-ctf` with both file and pipe-recorded inputs. It checks `libbabeltrace` support, records a callgraph workload, converts into a temp directory, and only verifies the directory exists and is non-empty. Dependencies are babeltrace-linked perf and conversion support. Integration role is format-conversion smoke coverage. Risk: does not validate CTF content semantics, just successful materialization.
