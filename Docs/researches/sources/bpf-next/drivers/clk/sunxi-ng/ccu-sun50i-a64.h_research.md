# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a64.h

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a64.h`
Local numbering shim for the A64 CCU that supplements `dt-bindings/clock/sun50i-a64-ccu.h` and reset IDs with internal/derived clock indices such as `CLK_OSC_12M`, `CLK_PLL_AUDIO_BASE`, and `CLK_PLL_PERIPH0_2X`. Its main role is to give the C file stable indices for fixed-factor or non-direct clocks while leaving holes/comments for IDs exported elsewhere, and `CLK_NUMBER` sizes the onecell clock table. Study note: the numbering is intentionally sparse and comment-driven, so changes must stay aligned with the external dt-binding header or the `.hws[]` indexing in the driver will silently drift.
