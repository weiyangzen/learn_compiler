# Research: sources/bpf-next/drivers/clk/ti/clk-3xxx.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/clk-3xxx.c`
- OMAP3/AM35xx init and quirk file: defines custom `clk_hw_omap_ops` for modules whose IDLEST or companion-clock bits do not follow the default pattern, plus SoC-specific DT alias registration and DPLL5 USB workaround logic.
- Key symbols are the `omap3430es2_*find_idlest()` helpers, `am35xx_*find_idlest()/find_companion()`, the exported `clkhwops_*` descriptors, the alias tables (`omap3xxx_clks`, `omap3430es1_clks`, etc.), and `omap3_clk_lock_dpll5()`.
- Integration is with TI’s legacy clock enable/idle polling model and SoC boot init; visible risk is weak error handling around `clk_get()` / `clk_set_rate()` in the DPLL5 workaround path, but the file’s main value is documenting hardware-specific enable-status quirks.
