# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.c`
- Purpose: shared CCU driver for display-engine sub-blocks (DE2/DE3/DE33 variants), not the main SoC CCU.
- Important symbols/configuration: bus gates and module gates for mixers/writeback/rotator; paired divider definitions for generic SoCs (`de`) and A83T-specific parentage (`pll-de`); multiple `clk_hw_onecell_data`/reset maps and `sunxi_ccu_desc` variants selected by compatible string.
- Dependencies: Linux clock/reset APIs, sunxi-ng CCU helpers, and `ccu-sun8i-de2.h`.
- Integration role: `sunxi_de2_clk_probe()` enables parent bus/mod clocks, deasserts reset, performs DE33-specific register writes for H616, then registers the appropriate clock/reset descriptor from DT match data.
- Risks: correctness depends on external bus/mod clocks and reset controller being available; DE33 magic writes at `0x24`/`0x28` are unexplained except by comment; some reset maps intentionally omit shared reset lines.
- Study notes: this is a good example of one driver serving multiple hardware cuts by swapping only the exported clock table and reset map.
