# Research: sources/bpf-next/arch/arm/mach-sa1100/pm.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/pm.c`
SA11x0 suspend entry path that saves a narrow register set, programs resume address in `PSPR`, invokes `cpu_suspend()`, and restores GPIO/PPC/SDLC state after resume. Integration depends on `sleep.S`/`sa1100_finish_suspend`; study note is that only selected registers are preserved, so platform-dependent state must live elsewhere.
