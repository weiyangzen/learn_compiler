# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_bpf2bpf_simple.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_bpf2bpf_simple.c`
Purpose: minimal fexit-on-BPF-subprog packet metadata access test. Important symbols are local `struct sk_buff { unsigned int len; }`, result global `test_result`, and `test_main2()`; integration is a reduced version of the more complex BPF-to-BPF tracing file.
