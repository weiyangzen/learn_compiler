# Research: sources/bpf-next/arch/powerpc/platforms/amigaone/setup.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/amigaone/setup.c`
- Purpose/role: complete AmigaOne platform setup: PCI host bridge discovery, i8259 IRQ init, ISA legacy resource reservation, firmware-style restart, and probe-time CPU/DMA quirks.
- Key symbols/deps: `amigaone_add_bridge()`, `amigaone_discover_phbs()`, `amigaone_init_IRQ()`, `amigaone_restart()`, `amigaone_probe()`, `setup_indirect_pci()`, `i8259_init()`, `__flush_disable_L1()`.
- Risks/study notes: deliberately clears `CPU_FTR_NEED_COHERENT` because coherent access hangs the system; restart jumps to firmware via `rfi`, and PCI discovery assumes MAI Articia-S host bridge layout.
