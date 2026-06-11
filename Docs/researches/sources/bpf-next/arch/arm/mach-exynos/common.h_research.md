# Research: sources/bpf-next/arch/arm/mach-exynos/common.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/common.h`
- Purpose and role: main Exynos SoC-identification and PM/SMP interface header.
- Key symbols/config: SoC ID/mask constants, `soc_is_exynos*()` helpers, firmware/boot-flag constants, exported PM/SMP functions, global base pointers (`sysram_*`, `pmu_base_addr`), and raw PMU accessors.
- Dependencies, risks, study notes: this header is the coordination point between machine code, firmware, PM, and SMP subsystems. Many declarations expose cross-file ABIs not visible here; the ID helpers are compile-time gated by Kconfig.
