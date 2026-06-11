# Research: sources/bpf-next/arch/powerpc/platforms/44x/soc.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/soc.c`
Purpose: common PPC4xx SoC support for L2-cache enable/error handling and reset. Important symbols: `ppc4xx_l2c_probe()` maps DCRs from DT, installs `l2c_error_handler()`, disables SRAM, configures/clears/enables L2, and logs cache size; `ppc4xx_reset_system()` selects reset scope from CPU-node `reset-type`. Dependencies are heavy on DCR access, OF property parsing, IRQ registration, and low-level SPR manipulation. Integration role: `arch_initcall(ppc4xx_l2c_probe)` makes cache setup automatic for matching DTs, and `ppc4xx_reset_system` is reused by multiple 44x machine definitions. Risks/study notes: polling loops have no timeout, DCR property layout is assumed exact, and reset behavior silently falls back to full system reset if DT omits or misstates `reset-type`.
