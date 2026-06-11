# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_arg_fail.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_arg_fail.c`
- Purpose: wrapper to run the negative verifier suite for stack-argument support.
- Important symbols: `test_stack_arg_fail()` is just `RUN_TESTS(stack_arg_fail)`, delegating discovery/execution to the selftest macro and generated skeleton.
- Dependencies: `stack_arg_fail.skel.h` and the harness macro machinery in `test_progs.h`.
- Integration role: keeps fail-case enumeration inside the BPF object rather than userspace.
- Risks/study notes: no local assertions or explanatory logic here; all semantics live in unseen skeleton metadata/program annotations.
