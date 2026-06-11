# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_read_macros.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_read_macros.c`
Demonstrates `BPF_PROBE_READ`, `BPF_CORE_READ`, `BPF_PROBE_READ_USER`, and `BPF_CORE_READ_USER` on nested `callback_head` pointers. Kernel-side pointers are initialized inside the program, user pointers are provided externally, and output globals capture the final function-pointer value; useful for studying macro-generated chained loads.
