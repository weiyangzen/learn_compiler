# Research: sources/bpf-next/drivers/clk/microchip/clk-mpfs.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/clk-mpfs.c`
- Purpose/integration: Main PolarFire MSS/core-complex clock driver (`microchip,mpfs-clkcfg`), exposing the MSS PLL internal clock, its four outputs, CFG divider clocks (CPU/AXI/AHB/RTCREF), and a large set of peripheral gate clocks. It supports both current syscon-based DT format and an older two-resource format.
- Important details/risks: Important symbols are `mpfs_clk_regmap_config`, divider tables for CPU/AXI/AHB/RTCREF, `CLK_MSSPLL_INTERNAL` as an internal-only ID, and the critical peripheral gates marked `CLK_IS_CRITICAL`. Risks include dual probe paths with different resource expectations, regmap bit-update correctness for divider programming, and preserving critical clocks such as DDRC/FIC/RTC/UART0 that are documented as unsafe to gate.
