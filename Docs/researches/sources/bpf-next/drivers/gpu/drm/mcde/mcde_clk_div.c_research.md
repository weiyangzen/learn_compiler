# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_clk_div.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_clk_div.c`
Implements two internal FIFO clock-divider providers (`fifoa`, `fifob`) via the common clock framework, backed by MCDE `CR[A/B]1` registers. Important symbols are `mcde_clk_div_choose_div()`, `mcde_clk_div_set_rate()`, and `mcde_init_clock_divider()`; integration is through `mcde->lcd_clk` as parent and `mcde->fifoa_clk`/`fifob_clk` consumed by `mcde_display.c`, with visible caveats like fixed parent selection, no disable op, and a likely edge-case around the excluded maximum divisor in the search loop.
