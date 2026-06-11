# Research: sources/bpf-next/tools/testing/selftests/sched_ext/exit.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit.c`
Purpose: iterates all exit cases, loading a fresh skeleton each time and checking that exit metadata matches the requested callback. Key symbols: loop over `enum exit_test_case`, single-CPU skip for `EXIT_SELECT_CPU`, wait loop on `uei.kind`, assertions on `uei.kind`, `exit_code`, and `uei.msg`. Dependencies/integration: relies on stringified numeric exit message from BPF side. Risks/study notes: good example of reusing one BPF program with different rodata to test multiple paths.
