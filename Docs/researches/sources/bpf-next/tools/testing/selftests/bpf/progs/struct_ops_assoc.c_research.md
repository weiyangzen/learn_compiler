# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc.c`
Tests that a kfunc can resolve the correct associated `struct_ops` instance when multiple maps of the same type exist. Two callbacks (`test_1_a`, `test_1_b`) return different magic values, and both tracepoint/syscall probes call `bpf_kfunc_multi_st_ops_test_1_assoc()` and count mismatches in `test_err_a/test_err_b`; the key risk is ambiguous association resolution.
