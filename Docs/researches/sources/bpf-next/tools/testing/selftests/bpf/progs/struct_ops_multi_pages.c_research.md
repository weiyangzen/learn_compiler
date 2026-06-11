# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_multi_pages.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_multi_pages.c`
Large struct_ops surface test that defines 40 tiny trampolines through macros and links all of them into one ops map. Its role is loader/trampoline stress across multiple pages rather than algorithmic behavior; study it for section naming and large `.struct_ops.link` initializers.
