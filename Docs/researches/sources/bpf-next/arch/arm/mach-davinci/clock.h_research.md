# Research: sources/bpf-next/arch/arm/mach-davinci/clock.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/clock.h`
- Purpose and role: PLL register offsets and timing constants used by C and assembly PM code.
- Key symbols/config: `PLLCTL`, `PLLM`, `PLLDIV*`, enable/reset bits, and delay constants `PLL_BYPASS_TIME`, `PLL_RESET_TIME`, `PLL_LOCK_TIME`.
- Dependencies, risks, study notes: included by `pm.c` and `sleep.S`; these timing constants encode hardware assumptions from OMAP-L138 docs.
