# Research: sources/bpf-next/drivers/clk/clk-npcm7xx.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-npcm7xx.c`
- Purpose: Nuvoton NPCM7xx clock tree initialization, mostly reflecting bootloader-programmed PLL/mux/divider state into CCF.
- Key symbols: custom PLL `recalc_rate` over `PLLCON*`; static mux/divider tables encode register layout and exported clock IDs; `npcm7xx_clk_init()` ioremaps the block, registers PLLs/fixed divs/muxes/dividers, and adds a onecell provider.
- Integration: early `CLK_OF_DECLARE` only, using common mux/divider helpers plus custom PLL wrappers.
- Risks/study notes: the file comment says clocks are bootloader-initialized and “allow only reading”, but muxes/dividers are registered with normal mutable helper ops, so the framework can still change them unless callers avoid doing so.
