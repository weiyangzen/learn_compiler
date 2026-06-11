# Research: sources/bpf-next/drivers/clk/imx/clk-imx8mm.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8mm.c`
- Purpose: full platform clock driver for i.MX8M Mini, covering ANATOP PLL setup, CCM composite roots, and CCGR leaf gates.
- Important symbols/config: the large `imx8mm_*_sels[]` tables define mux parents for virtually every root; `share_count_*` implement shared gate-bit reference counting for SAI/PDM/display/NAND groups; `imx8mm_clocks_probe()` builds `hws[]`; DRAM uses `imx8m_clk_hw_fw_managed_composite*()` because TF-A manages those clocks outside Linux.
- Dependencies: `dt-bindings/clock/imx8mm-clock.h`, `clk.h` helpers (`imx8m_clk_hw_composite*`, PLL14xx helpers, CPU helper), DT nodes `"fsl,imx8mm-anatop"` and `"fsl,imx8mm-ccm"`, plus common-clock framework registration.
- Integration role: creates fixed/ext inputs, PLL ref muxes/bypass/gates, fixed-factor SYS PLL outputs, core and bus roots, IP clocks, CCGR gates, the CPU clock `IMX8MM_CLK_ARM`, exports a single onecell provider, and registers UART clock aliases.
- Risks and study notes: `clk_hw_data` and `hws` are file-global singletons, so the driver assumes one instance; failure paths partly rely on manual `imx_unregister_hw_clocks()` and do not unwind every early allocation/map; several enum IDs intentionally alias the same `clk_hw` for backward compatibility; read the file in layers: ANATOP PLLs -> CCM composites -> CCGR gates.
