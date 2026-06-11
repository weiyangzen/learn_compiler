# Research: sources/bpf-next/arch/mips/include/asm/vga.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vga.h`
- MIPS VGA text-memory helpers mapping VGA RAM into uncached KSEG1 and forcing little-endian access semantics for text mode.
- Important symbols: `VGA_MAP_MEM`, `vga_readb/writeb`, `scr_writew`, `scr_readw`, `scr_memsetw`, and `VT_BUF_HAVE_*` flags.
- Study note: the explicit endian conversions matter because VGA/MDA text memory is little-endian regardless of CPU endianness.
