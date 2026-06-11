# Research: sources/bpf-next/arch/arm/mach-davinci/pm.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/pm.c`
- Purpose and role: high-level DaVinci suspend-to-RAM orchestration for DA850.
- Key symbols/config: `struct davinci_pm_config pm_config`, `davinci_pm_suspend()`, `davinci_pm_enter()`, `davinci_pm_init()`, and SRAM relocation via `sram_alloc()`/`davinci_sram_push()`.
- Dependencies, risks, study notes: depends on muxing RTC alarm wakeup, mapped DDR/PLL/PSC bases, and the `davinci_cpu_suspend` SRAM stub from `sleep.S`. The PM config struct layout is assembly ABI and must stay in sync with `sleep.S`.
