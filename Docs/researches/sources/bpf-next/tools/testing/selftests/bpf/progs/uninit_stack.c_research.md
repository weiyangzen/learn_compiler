# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uninit_stack.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uninit_stack.c`
Purpose: verifier tests for uninitialized stack reads and stack-state transitions after helper calls. Important symbols: naked programs `read_uninit_stack_fixed_off`, `read_uninit_stack_var_off`, `helper_uninit_to_misc`, and local helper `dummy()`. Dependencies/integration: uses raw BPF assembly plus `__msg` annotations from `bpf_misc.h`. Risks/study: important cases are fixed vs variable offsets, wrong-size spill/read handling, and conversion of uninitialized stack bytes to `STACK_MISC` after `bpf_probe_read_user()`.
