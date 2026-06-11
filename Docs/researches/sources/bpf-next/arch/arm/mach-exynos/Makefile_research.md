# Research: sources/bpf-next/arch/arm/mach-exynos/Makefile

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/Makefile`
- Purpose and role: build composition for Exynos base, secure monitor wrappers, PM, suspend, and SMP/MCPM.
- Key symbols/config: always `exynos.o exynos-smc.o firmware.o`; optional `pm.o sleep.o`, `suspend.o`, `platsmp.o headsmp.o`, `mcpm-exynos.o`.
- Dependencies, risks, study notes: `mcpm-exynos.o` is forced to `-march=armv7-a`, hinting at low-level CPU-control code outside this subset.
