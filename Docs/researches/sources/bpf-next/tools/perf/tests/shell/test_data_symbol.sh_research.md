# Research: sources/bpf-next/tools/perf/tests/shell/test_data_symbol.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_data_symbol.sh`
Tests data-symbol resolution in `perf mem report -s symbol_daddr`. It gates on `perf mem` event availability and symbol `workload_datasym_buf1`, handles AMD IBS-specific quirks and `--ldlat`, records `perf test -w datasym`, and verifies reported offsets are only `+0x0` or `+0x38`. Dependencies are memory profiling PMUs, the datasym test workload, and architecture/vendor-specific behavior. Integration role is functional validation that sampled data addresses resolve to the correct symbol+offset. Risk: vendor-specific branching is significant, especially on AMD.
