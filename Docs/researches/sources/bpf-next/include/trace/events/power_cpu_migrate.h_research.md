# Research: sources/bpf-next/include/trace/events/power_cpu_migrate.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/power_cpu_migrate.h`
Purpose: traces power-domain CPU migration begin/finish/current events. Important symbols/configuration: macro-generated `cpu_migrate_begin`, `_finish`, and `_current` all share `timestamp` and `cpu_hwid`; `CPU_MIGRATE_ALL_CPUS` is defined as a special whole-cluster marker, and the file overrides `TRACE_INCLUDE_FILE` to `power_cpu_migrate`. Dependencies: `linux/tracepoint.h`. Integration role: extends the `power` trace system with migration-specific events while keeping event definitions compact. Risks/study notes: consumers must understand the special high-bit `CPU_MIGRATE_ALL_CPUS` sentinel, and event naming rather than payload distinguishes the three phases.
