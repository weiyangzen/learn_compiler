# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_recursive_target.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_recursive_target.c`
Purpose: pair of dummy targets for recursive fentry attachment and attach_btf-presence tests. Important symbols are `test1()` on `fentry/bpf_testmod_fentry_test1` and `fentry_target()` on `raw_tp/sys_enter`; integration is test harness plumbing, not algorithmic logic.
