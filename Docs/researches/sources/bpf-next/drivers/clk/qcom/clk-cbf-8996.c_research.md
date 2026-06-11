# Research: sources/bpf-next/drivers/clk/qcom/clk-cbf-8996.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-cbf-8996.c`
- Platform driver for the MSM8996 CPU Bus Fabric clock: sets up one Alpha PLL, a fixed `/2` postdiv, a parent-select mux, and optional interconnect clock registration.
- Key pieces are `cbfpll_config`, `cbf_pll` using `CLK_ALPHA_PLL_TYPE_HUAYRA_APSS` with `clk_alpha_pll_hwfsm_ops`, `clk_cbf_8996_mux_determine_rate()` with the 600 MHz threshold, and the notifier that forces PLL/2 during downward transitions across that threshold.
- Risks/study notes: probe mutates global static state for the `msm8996pro` compatible (`post_div_val`, `div`), so the design assumes a single instance; early init sequencing is hardcoded with raw register writes and `udelay()`; ICC registration is optional and changes integration behavior under `CONFIG_INTERCONNECT`.
