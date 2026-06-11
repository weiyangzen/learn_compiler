# Research: sources/bpf-next/arch/sparc/kernel/leon_pmc.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_pmc.c`
Purpose: LEON CPU idle/power-down hook installation, with special fixup sequences for specific system IDs. Key symbols are `pmc_leon_need_fixup()`, `pmc_leon_idle_fixup()`, `pmc_leon_idle()`, and late init `leon_pmc_install()`. Dependencies are global `amba_system_id`, LEON MMIO base `leon3_irqctrl_regs`, `sparc_idle`, and ASI bypass access in inline asm. Integration role: platform-specific override of the idle path for sparc LEON systems, selected only when `sparc_cpu_model == sparc_leon`. Risk/study note: the fixup path assumes a non-cacheable APB access after `wr %asr19`; that sequence is hardware-workaround-specific and should be preserved exactly.
