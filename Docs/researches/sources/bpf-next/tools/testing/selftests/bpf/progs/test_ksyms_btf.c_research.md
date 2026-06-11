# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf.c`
Typed-BTF ksym selftest that reads real kernel globals and percpu data through `bpf_per_cpu_ptr()` and `bpf_this_cpu_ptr()`. Important symbols are `runqueues`, `bpf_prog_active`, and output globals capturing addresses and values. It integrates as positive coverage for typed ksym access and percpu helper semantics.
