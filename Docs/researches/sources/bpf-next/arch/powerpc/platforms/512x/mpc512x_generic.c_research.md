# Research: sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_generic.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/mpc512x_generic.c`
Purpose: generic machine definition for simple MPC512x boards that only need shared SoC setup. Important symbols: supported compatibility list `board[]`, early probe `mpc512x_generic_probe()`, and `define_machine(mpc512x_generic)` reusing shared init/IRQ/restart hooks. Dependencies are shared MPC512x helpers and IPIC IRQ fetch. Integration role: equivalent to the generic 44x/52xx board files, selecting this machine solely from DT compatibility. Study note: probe always returns success after `mpc512x_init_early()`, so the compatibility table is the only board filter.
