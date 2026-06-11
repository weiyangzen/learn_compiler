# Research: sources/bpf-next/arch/powerpc/platforms/powernv/subcore.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/subcore.c`
Purpose: implements POWER8 core split/unsplit policy, synchronization, and sysfs control via `subcores_per_core`. Key pieces are `new_split_mode`, per-CPU `split_state`, `unsplit_core()`, `split_core()`, `cpu_update_split_mode()`, and the sysfs store/show path.

Dependencies/integration: relies on stop-machine, per-core thread topology (`threads_per_core`, `threads_per_subcore`), OPAL SLW patching, and the assembly helper for secondaries. Risks include global-state choreography without an explicit long-lived lock, assumptions that all threads are present/aligned, and sysfs-triggered topology changes that are blocked only when KVM HV mode is active.
