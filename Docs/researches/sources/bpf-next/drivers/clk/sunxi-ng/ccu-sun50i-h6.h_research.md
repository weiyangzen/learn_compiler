# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6.h

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6.h`
Sparse local ID header for the H6 CCU, defining internal/derived clocks like `CLK_OSC12M`, `CLK_PLL_PERIPH0_4X`, and `CLK_PLL_AUDIO_BASE` while relying on dt-bindings for the rest. It exists so the C driver can index generated clocks and export them through `clk_hw_onecell_data` with a consistent `CLK_NUMBER`. Study note: comments document which groups are intentionally exported; the gaps are part of the ABI layout, so renumbering would break the mapping.
