# Research: sources/bpf-next/arch/mips/pic32/pic32mzda/init.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/pic32mzda/init.c`
Purpose: PIC32MZDA platform bootstrap, DT setup, command-line init, and OF platform population. Key symbols: `plat_mem_setup()`, `prom_init()`, SDHCI auxdata `sdhci_data`, `pic32_of_prepare_platform_data()`, and `plat_of_setup()`. Dependencies: firmware FDT access, OF core, PIC32 config/early-console helpers, and `pic32_set_sdhci_adma_fifo_threshold()` as aux platform data. Integration role: loads DT, synchronizes command line, optionally starts early console, initializes config block, then populates platform devices from DT at `arch_initcall`. Risks/study notes: auxdata preparation mutates lookup table entries by scanning DT at runtime; panic-on-failure behavior makes DT population mandatory.
