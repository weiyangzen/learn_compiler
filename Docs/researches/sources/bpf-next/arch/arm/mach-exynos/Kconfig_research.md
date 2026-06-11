# Research: sources/bpf-next/arch/arm/mach-exynos/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/Kconfig`
- Purpose and role: Samsung Exynos architecture menu for Exynos3/4/5 and specific SoCs, plus PM/SMP/MCPM feature selection.
- Key symbols/config: `ARCH_EXYNOS`, `ARCH_EXYNOS3/4/5`, SoC toggles (`SOC_EXYNOS3250`, `SOC_EXYNOS5420`, etc.), `EXYNOS_MCPM`, `EXYNOS_CPU_SUSPEND`.
- Dependencies, risks, study notes: Kconfig decides whether suspend assembly (`sleep.o`, `pm.o`, `suspend.o`) and SMP/MCPM code are built. PM behavior differs materially by SoC family.
