# Research: sources/bpf-next/arch/arm/mach-exynos/exynos-smc.S

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/exynos-smc.S`
- Purpose and role: thin assembly wrapper issuing an Exynos secure monitor call.
- Key symbols/config: `ENTRY(exynos_smc)`, saves `r4-r11, lr`, does `dsb`, then `smc #0`.
- Dependencies, risks, study notes: pure firmware ABI shim. Calling convention is documented in the comment; correctness depends on C callers supplying the expected register arguments.
