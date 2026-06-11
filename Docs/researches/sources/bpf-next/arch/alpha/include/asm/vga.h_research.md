# Research: sources/bpf-next/arch/alpha/include/asm/vga.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/vga.h`
Purpose: VGA text/VRAM access helpers that understand Alpha MMIO vs normal RAM and optional VGA hose relocation. Key symbols: `scr_writew/readw/memsetw`, `vga_readb/writeb`, `FIXUP_IOADDR_VGA`, `FIXUP_MEMADDR_VGA`, `VGA_MAP_MEM`. Depends on `asm/io.h`, optional `CONFIG_VGA_HOSE`, and `pci_vga_hose`. Risks/study: helpers branch on `__is_ioaddr()`, so address classification from `asm/io.h` directly affects console correctness.
