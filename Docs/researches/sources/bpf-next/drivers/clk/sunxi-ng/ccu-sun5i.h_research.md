# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun5i.h

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun5i.h`
Local clock-index header for the sun5i family, layered over the shared sun5i dt-binding clock/reset headers and documenting which derived clocks are exported or intentionally left as gaps. It mainly exists so the common driver can index generated clocks like `CLK_PLL_AUDIO_*`, `CLK_PLL_VIDEO0_2X`, and `CLK_TCON_CH1_SCLK`, with `CLK_NUMBER` covering the full exported range. Risk/study point: this file is part of a manually curated sparse index space for three SoC variants, so apparently small edits can desynchronize multiple variant onecell tables at once.
