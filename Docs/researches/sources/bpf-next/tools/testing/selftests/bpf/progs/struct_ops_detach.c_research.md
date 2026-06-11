# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_detach.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_detach.c`
Regression test for libbpf detach handling when an object contains only a `.struct_ops.link` map plus an ordinary `.text` subprogram (`dangling_subprog`) and no entry BPF programs. Its role is object-loader robustness rather than runtime logic.
