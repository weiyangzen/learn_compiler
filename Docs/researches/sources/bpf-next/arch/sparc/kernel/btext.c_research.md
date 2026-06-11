# Research: sources/bpf-next/arch/sparc/kernel/btext.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/btext.c`
Purpose: very-early framebuffer text console used during boot. Important symbols: display property parsing in `btext_initialize()`, glyph rendering in `draw_byte_*()`, `btext_console`, and `btext_find_display()`. Integration/risk/study: this depends on PROM display properties and `font_sun_8x16`; the code explicitly lacks PCI `reg` parsing and uses wraparound instead of scrolling because `NO_SCROLL` is defined.
