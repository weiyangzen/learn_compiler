# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dummy_st_ops.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dummy_st_ops.c`
- Purpose: exercises dummy struct-ops-like programs via `bpf_prog_test_run_opts()` rather than actual struct ops attach. Covers unsupported attach rejection, return value propagation, pointer argument mutation plus fentry tracing, multiple-argument marshalling, sleepable execution, and nullability rejection.
- Dependencies/integration: uses `dummy_st_ops_success.skel.h`, `dummy_st_ops_fail.skel.h`, and `trace_dummy_st_ops.skel.h`. Risks/study notes: ABI contract is encoded in the `__u64 args[]` layout and `struct bpf_dummy_ops_state`; good reference for test-run invocation of BPF callbacks with synthetic arguments.
