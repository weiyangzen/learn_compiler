# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kernel_flag.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kernel_flag.c`
Purpose: tests that a kernel-flag gatekeeper LSM program distinguishes ordinary skeleton loads from kernel-originated BPF syscalls used by a light skeleton. Important symbols are `test_kernel_flag__attach()`, `monitored_tid`, `kfunc_call_test__open_and_load()` expected to pass, and `kfunc_call_test_lskel__open_and_load()` expected to fail. Dependencies: `test_kernel_flag.skel.h`, normal and light skeleton variants of `kfunc_call_test`. Risks/study notes: behavior is intentionally loader-specific, so this is more about invocation path provenance than program logic.
