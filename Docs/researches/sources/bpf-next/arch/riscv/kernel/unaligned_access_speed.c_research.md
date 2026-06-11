# Research: sources/bpf-next/arch/riscv/kernel/unaligned_access_speed.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/unaligned_access_speed.c`
Measures and classifies scalar/vector misaligned access performance, feeding hwprobe results and static-branch tuning. It benchmarks word-based copies against byte-based copies over intentionally misaligned buffers and records per-CPU speed classes.

Key pieces are `measure_cycles()`, `compare_unaligned_access()`, boot-time checks `check_unaligned_access_speed_all_cpus()` / `vec_check_unaligned_access_speed_all_cpus()`, per-CPU state vars, and static key `fast_unaligned_access_speed_key`. Command-line overrides `unaligned_scalar_speed=` and `unaligned_vector_speed=` can force classifications. CPU hotplug hooks reuse prior measurements or measure new CPUs on demand.

Integration role is optimization and ABI reporting rather than correctness. Risks are benchmark sensitivity and heterogeneity handling: mixed fast/slow systems disable the fast static branch, and vector probing is asynchronous via a kthread plus hwprobe completion synchronization.
