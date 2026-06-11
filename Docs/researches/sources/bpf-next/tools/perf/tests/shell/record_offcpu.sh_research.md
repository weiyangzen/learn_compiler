# Research: sources/bpf-next/tools/perf/tests/shell/record_offcpu.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record_offcpu.sh`
Functional test suite for `perf record --off-cpu`. It gates on root and `HAVE_BPF_SKEL`, verifies presence of synthesized `offcpu-time` events, child-process coverage, and threshold behavior by distinguishing “direct” versus end-of-record dummy-timestamp samples. Dependencies are BPF-based off-CPU support, `perf evlist/report/script`, and timestamp filtering in `perf script`. Integration role is correctness coverage for off-CPU profiling semantics, especially threshold handling. Study note: `dummy_timestamp` is derived from an `OFF_CPU_TIMESTAMP` sentinel and compared via `perf script --time`.
