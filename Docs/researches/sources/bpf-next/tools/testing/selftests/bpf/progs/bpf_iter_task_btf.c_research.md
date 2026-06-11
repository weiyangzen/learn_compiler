# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_btf.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_btf.c`
`iter/task` sleepable-style BTF pretty-printer using `bpf_seq_printf_btf()` and `bpf_core_type_id_kernel(struct task_struct)`, tracking successes and benign `-ERANGE` cases. Role is BTF pretty-print capability testing gated by `__builtin_btf_type_id`.
