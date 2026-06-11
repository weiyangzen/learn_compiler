# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-de2.h`
- Purpose: ID header for DE2-family sub-CCU clocks.
- Important symbols/configuration: intermediary divider IDs `CLK_MIXER0_DIV` etc. are explicitly “not exported”; separate count macros for variants with and without rotator support.
- Dependencies: `sun8i-de2` clock/reset DT bindings.
- Integration role: lets each variant’s `clk_hw_onecell_data.num` match the hardware block shape.
- Risks: the same clock names exist across variants with different exported set sizes; using the wrong count macro would expose nonexistent clocks.
- Study notes: very small header, but it encodes the variant split central to `ccu-sun8i-de2.c`.
