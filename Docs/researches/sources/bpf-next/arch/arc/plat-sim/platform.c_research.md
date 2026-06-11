# Research: sources/bpf-next/arch/arc/plat-sim/platform.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-sim/platform.c`
Purpose: machine-description registration for ARC simulation targets. Important symbols are `simulation_compat[]` with ISA-dependent DT compatibles and the `MACHINE_START(SIMULATION, "simulation")` block. Dependencies are only init and machine-description infrastructure. Integration role: selects the generic simulation platform callbacks during early DT compatibility matching. Risk/study note: there is intentionally almost no board logic here; any simulator-specific behavior must live elsewhere.
