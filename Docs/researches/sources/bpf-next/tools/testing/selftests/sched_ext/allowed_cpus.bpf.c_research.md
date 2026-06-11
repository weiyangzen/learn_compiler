# Research: sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.bpf.c`
Purpose: struct_ops scheduler validating `scx_bpf_select_cpu_and()` and explicit allowed-CPU masking. Key symbols: global `allowed_cpumask` kptr, `validate_idle_cpu()`, `allowed_cpus_select_cpu`, `allowed_cpus_enqueue`, sleepable `allowed_cpus_init`, and syscall prog `select_cpu_from_user`. Dependencies/integration: uses `scx/common.bpf.h`, `bpf_cpumask_*`, UEI exit recording, and exports `allowed_cpus_ops` for userspace attachment. Risks/study notes: only first online CPU is allowed, so the test is intentionally restrictive; it checks both scheduler path and userspace-triggered helper behavior.
