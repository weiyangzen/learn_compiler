# Research: sources/bpf-next/arch/arm/mach-exynos/sleep.S

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/sleep.S`
- Purpose: low-level resume entry points for Exynos sleep paths, including secure-firmware-assisted non-secure resume and optional L2C-310 reinitialization.
- Important symbols: `exynos_cpu_resume`, `exynos_cpu_resume_ns`, exported data `cp15_save_power`/`cp15_save_diag`, literal magic word `0x2bedf00d`.
- Dependencies/integration/risk: relies on `cpu_resume`, `smc` ABI, saved `l2x0_saved_regs`, and Cortex-A9 CP15 restore semantics; assembly must match firmware expectations exactly, especially register clobbering and physical-address relocation.
