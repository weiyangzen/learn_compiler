# Research: sources/bpf-next/drivers/clk/imx/clk-imx8mn.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8mn.c`
- Purpose: i.MX8M Nano clock-tree driver, structurally similar to 8MM but with Nano-specific PLL lineup, media/audio roots, and M7-related paths.
- Important symbols/config: `m7_alt_pll_*` and `video_pll_*` replace some 8MM-specific pieces; `share_count_*` cover SAI2/3/5/6/7, display/media, PDM, and NAND shared gates; `imx8mn_clocks_probe()` wires PLLs, composites, CCGR gates, and the CPU clock.
- Dependencies: `dt-bindings/clock/imx8mn-clock.h`, ANATOP compatible `"fsl,imx8mn-anatop"`, platform CCM resource, and the same `clk.h` helper family used by other i.MX8M drivers.
- Integration role: exports the SoC clock provider, registers core/bus/media/audio clocks, models TF-A-managed DRAM clocks with `fw_managed` helpers, and calls `imx_register_uart_clocks()` after provider setup.
- Risks and study notes: same singleton-style globals as 8MM; many mux tables include `"dummy"` placeholders, so unsupported hardware selections remain representable; shared media/display gates at `0x45d0` couple multiple outputs through one reference count; compare against `clk-imx8mm.c` to spot Nano-specific deltas quickly.
