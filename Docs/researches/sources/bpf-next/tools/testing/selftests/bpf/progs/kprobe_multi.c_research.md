# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi.c`
Purpose: positive tests for `kprobe.multi` and `kretprobe.multi`, both wildcard and manual attach modes, with optional attach-cookie validation. It tracks hits for eight core test functions and three test-module functions via `bpf_get_func_ip()` and `bpf_get_attach_cookie()`, using an `fentry` trigger program to make those functions execute. Study note: this is the baseline feature file for multi-kprobe attachment behavior.
