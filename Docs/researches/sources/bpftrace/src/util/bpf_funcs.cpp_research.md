# Research: sources/bpftrace/src/util/bpf_funcs.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/bpf_funcs.cpp`
Materializes an array of BPF helper names from libbpf’s `__BPF_FUNC_MAPPER` macro and implements stream output for `bpf_func_id`. Dependency is the kernel/libbpf helper enum/macro contract. It integrates debugging/logging with symbolic helper names. Risk: array indexing assumes enum values map directly to generated table order.
