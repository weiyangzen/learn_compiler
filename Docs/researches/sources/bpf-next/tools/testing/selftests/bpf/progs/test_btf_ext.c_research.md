# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_ext.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_ext.c`
Very small program aimed at BTF.ext generation/inspection. `global_func()` is an XDP entry that calls private `f0()`, and `__sink(a)` forces a local variable to survive; the file is about emitted func/line info, not logic.
