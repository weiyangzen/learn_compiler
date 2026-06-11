# Research: sources/bpf-next/arch/powerpc/kernel/btext.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/btext.c`
- Purpose: early-boot framebuffer text console for PowerPC, used before the full console stack is ready.
- Important symbols: global display state (`g_loc_X/Y`, `dispDevice*`, `boot_text_mapped`), setup/mapping functions (`btext_setup_display()`, `btext_map()`, `btext_find_display()`), render helpers (`draw_byte_*()`, `btext_drawchar()`, `btext_drawhex()`), and `udbg_init_btext()`.
- Dependencies: OF properties (`width/height/depth/linebytes/address` and bootx variants), `ioremap_wc()/iounmap()`, firmware font `font_sun_8x16`, cache flush asm (`dcbst`, `sync`), and optional 32-bit BAT setup via `btext_prepare_BAT()`.
- Integration role: boot diagnostics/output path; also hooks `udbg_putc` so generic early debug printing can target the framebuffer.
- Risks/study notes: no scrolling by default (`NO_SCROLL`), instead wraps and clears lines; assumes simple packed pixel formats 8/16/24/32; address discovery is OF-property-based and explicitly incomplete for generic PCI `reg` parsing.
