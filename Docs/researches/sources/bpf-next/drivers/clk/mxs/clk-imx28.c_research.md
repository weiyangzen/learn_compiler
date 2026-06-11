# Research: sources/bpf-next/drivers/clk/mxs/clk-imx28.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mxs/clk-imx28.c`
- Purpose: i.MX28 clock tree setup, broader than i.MX23 with multiple PLLs, more SSP/SAIF instances, ENET/PTP, USB PHYs, and clkdev export for `enet_out`.
- Important symbols: `mxs_saif_clkmux_select()`, `clk_misc_init()`, `enum imx28_clk`, `mx28_clocks_init()`, `clks_init_on[]`.
- Dependencies: same MXS helper layer plus `clkdev.h` for `clk_register_clkdev()`, DIGCTRL/CLKCTRL DT mappings, common CCF onecell provider.
- Integration role: registers the full SoC tree under `"fsl,imx28-clkctrl"` and exposes one named clkdev mapping for Ethernet output consumers.
- Risks: same weak mapping/error handling as i.MX23; `mxs_saif_clkmux_select()` mutates global DIGCTRL state outside the CCF graph, so callers must coordinate with clock topology assumptions.
- Study notes: FRAC0 is tuned so `ref_io0`/`ref_io1` default to 288 MHz, reflecting a board-support policy embedded in clock init.
