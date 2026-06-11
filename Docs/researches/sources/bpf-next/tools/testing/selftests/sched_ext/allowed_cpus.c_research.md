# Research: sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.c`
Purpose: userspace harness for the allowed-CPU scheduler test. Key symbols: `setup()` opens/loads skeleton, `test_select_cpu_from_user()` runs the syscall BPF prog via `bpf_prog_test_run_opts`, `run()` attaches struct_ops and checks `uei.kind == SCX_EXIT_NONE`. Dependencies/integration: depends on generated skeleton, libbpf, and `scx_test.h` macros; this test is registered into the shared `runner`. Risks/study notes: only lightly exercises runtime behavior by sleeping one second after attach; correctness is mostly enforced by BPF-side `scx_bpf_error()` checks.
