# Research: sources/bpf-next/drivers/clk/imx/clk-imx5.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx5.c`
- Purpose: early clock-tree bring-up for i.MX50/i.MX51/i.MX53 CCM blocks. It builds a shared IMX5 clock graph, then layers SoC-specific PLLs, muxes, gates, default parents/rates, and DT clock-provider registration.
- Important symbols/config: hard-coded PLL base addresses and `MXC_CCM_*` register-offset macros; parent-name tables like `standard_pll_sel[]`, `main_bus_sel[]`, `ipu_sel[]`; global `clk[IMX5_CLK_END]` and `clk_data`; `mx5_clocks_common_init()` for shared graph; `mx50_clocks_init()`, `mx51_clocks_init()`, `mx53_clocks_init()` registered via `CLK_OF_DECLARE`.
- Dependencies: Linux common clock framework, OF/iomap APIs, `dt-bindings/clock/imx5-clock.h`, SoC revision helpers (`mx51_revision()`, `mx53_revision()`, `imx_print_silicon_rev()`), and many `imx_clk_*` helpers from local `clk.h`.
- Integration role: this is the CCM root for the IMX5 family. Other drivers consume named clocks through the onecell provider and `clkdev` aliases such as `"cpu0"` and `"gpc_dvfs"`.
- Risks: heavy reliance on string-matched parent names and register bit positions; most `ioremap`, `of_iomap`, `clk_set_parent`, and `clk_set_rate` calls are not error-checked beyond `WARN_ON`; variant-specific wiring is easy to regress; the visible `ssi_apm_sels[] = { "ckih1", "lp_amp", "ckih2" }` spelling differs from the otherwise consistent `lp_apm` naming and is worth verifying.
- Study notes: read it in three layers: common tree, per-SoC additions, then boot-time policy changes. The `mx51` CCDR/CLPCR write sequence is a notable hardware workaround, not just normal clock registration.
