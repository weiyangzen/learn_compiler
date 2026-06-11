# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun5i.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun5i.c`
Legacy sun5i CCU implementation shared across A10s/A13/GR8, using early `CLK_OF_DECLARE` registration instead of a platform driver and defining variant-specific `clk_hw_onecell_data` tables over a mostly common clock tree. Key content is the older PLL/bus/peripheral clock model, the fixed-factor audio/video derivatives, the reset map, and `sun5i_ccu_init()` which directly maps registers and applies two policy fixups before calling `of_sunxi_ccu_probe()`: force the audio 1x divider to 1 and switch AHB’s parent to `pll-periph` to avoid CPU frequency-change side effects. Dependencies are the older sunxi CCU helper stack including `ccu_sdm.h` and `ccu-sun5i.h`; study/risk notes are the explicit datasheet corrections, variant pruning by hand-written `.hws[]` tables, and the fact that clock names/rates around the audio PLL no longer perfectly match because fractional/SDM support is partially hardwired.
