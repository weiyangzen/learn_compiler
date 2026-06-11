# Research: sources/bpf-next/tools/perf/tests/shell/test_arm_callgraph_fp.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_arm_callgraph_fp.sh`
Arm64-only regression for frame-pointer callgraph completeness. It requires `aarch64`, DWARF unwind support in the build, and the `leafloop` symbol, records `perf test -w leafloop` with `--call-graph fp -e cycles//u --user-callchains`, and checks `perf script` output contains the expected `leaf -> parent -> leafloop` chain. Dependencies are ARM64 unwind correctness and symbolized workload frames. Integration role is architecture-specific callchain validation. Risk: the regex is intentionally high-level but still assumes specific frame naming.
