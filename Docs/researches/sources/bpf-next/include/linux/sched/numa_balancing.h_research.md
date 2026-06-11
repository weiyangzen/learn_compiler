# Research: sources/bpf-next/include/linux/sched/numa_balancing.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/numa_balancing.h`
Purpose: scheduler/MM interface for automatic NUMA balancing. It defines fault classification flags, skip reasons, and task-level NUMA hooks.
Key symbols: `TNF_*`, `enum numa_vmaskip_reason`, `task_numa_fault()`, `task_numa_group_id()`, `set_numabalancing_state()`, `task_numa_free()`, `should_numa_migrate_memory()`.
Integration / risks / study notes: all real behavior is config-gated; disabled builds return conservative defaults, including always allowing migration in the stub. Fault flags encode locality/share/migration outcomes and are the visible ABI between fault sampling and scheduler placement policy.
