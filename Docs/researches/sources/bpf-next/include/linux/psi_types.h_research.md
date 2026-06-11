# Research: sources/bpf-next/include/linux/psi_types.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psi_types.h`
Purpose: PSI internal data model for tracked task states, resource states, trigger windows, per-CPU accounting, and group-level aggregation. Key definitions are `enum psi_task_count`, `enum psi_res`, `enum psi_states`, `struct psi_group_cpu`, `struct psi_window`, `struct psi_trigger`, and `struct psi_group`, all only present meaningfully under `CONFIG_PSI`. Integration is scheduler/accounting heavy with per-cpu cacheline layout and delayed work; risks are concurrency complexity, state-bit interpretation (`PSI_ONCPU`, `PSI_STATE_RESCHEDULE`), and feature shape changes when IRQ accounting is enabled.
