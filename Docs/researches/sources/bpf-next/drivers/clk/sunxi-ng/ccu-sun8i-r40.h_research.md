# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r40.h`
- Purpose: local clock ID header for the R40 CCU provider.
- Important symbols/configuration: IDs include derived fixed-factor outputs like `CLK_OSC_12M`, multiple periph/video 2x outputs, SATA-specific clocks, and `CLK_NUMBER` as `CLK_OUTB + 1`.
- Dependencies: R40 DT clock/reset binding headers.
- Integration role: used by `sun8i_r40_hw_clks` to expose the large R40 clock namespace consistently.
- Risks: many generated clocks are interleaved with primary PLLs; keeping these indices stable is critical because the provider exports a broad ABI surface.
- Study notes: the header’s comments are useful to distinguish exported root clocks from internal or derived helpers that still occupy ABI slots.
