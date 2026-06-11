# Research: sources/bpf-next/arch/csky/kernel/head.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/head.S`
Early boot entry. `_start` sets up the MMU, initializes the initial stack, and jumps into `csky_start`; the SMP secondary path additionally loads secondary MSA/PGD/stack state and jumps to `csky_start_secondary`. Integration is direct with linker symbols and setup code; risk is that these paths depend on low-level global variables being initialized exactly before secondary release.
