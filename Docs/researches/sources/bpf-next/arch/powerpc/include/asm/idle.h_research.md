# Research: sources/bpf-next/arch/powerpc/include/asm/idle.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/idle.h`
- Purpose: pSeries idle-accounting helpers for PURR/SPURR and runlatch transitions.
- Important symbols: per-CPU counters `idle_spurr_cycles`, `idle_entry_*_snap`, snapshot/update helpers, `pseries_idle_prolog()`, `pseries_idle_epilog()`, `read_this_idle_purr()`, `read_this_idle_spurr()`.
- Dependencies/integration: depends on lppaca fields, PURR/SPURR SPR reads, and runlatch control; only present under `CONFIG_PPC_PSERIES`.
- Risks/study notes: read helpers mutate accounting if called from idle context, so they are not pure accessors.
