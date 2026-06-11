# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8953.c

Source group: `group-001138-b13681bf2f4f`
Grouped report: `Docs/researches/groups/group-001138-b13681bf2f4f_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8953.c`
- Purpose: GCC driver for MSM8953 using the newer alpha-PLL framework. It registers clocks, resets, and power domains for `qcom,gcc-msm8953`, again mostly as declarative hardware metadata.
- Important symbols/configuration: layered PLL definitions (`gpll*_early`, postdiv `gpll*`, fixed-factor dividers for GPLL0/GPLL6), `gpll3_early_config`, `gcc_msm8953_hws[]` for exported divider HWS, many `clk_rcg2` sources and `clk_branch` gates, `gcc_msm8953_clocks[]`, `gcc_msm8953_resets[]`, `gcc_msm8953_gdscs[]`, and `gcc_msm8953_desc`. Probe only programs `gpll3_early` with `clk_alpha_pll_configure()`.
- Dependencies: Linux alpha PLL support (`clk-alpha-pll.h`) plus branch/RCG/common/GDSC/reset helpers, `regmap`, and DT clock IDs from `qcom,gcc-msm8953.h`.
- Integration role: supplies clocks for two BLSP instances, richer camera topology (CSI0/1/2, VFE0/1, CPP, four MCLKs, CSI PHY 3-phase clocks), MDSS dual-DSI pixel/byte/escape clocks, USB3, Venus, Oxili, RBCPR, and storage. `clk_hws` export is notable because some consumers can reference divider HWS directly.
- Visible design pattern: alpha PLL “early/postdiv” split is used instead of direct vote clocks. Parent maps frequently include divided PLL outputs (`GPLL0_DIV2`, `GPLL6_DIV2`) to reach common bus/peripheral rates cleanly. Some sources use `clk_rcg2_floor_ops` (`gfx3d`, `sdcc*`) to enforce floor behavior.
- GDSC details: more expressive than MSM8939. Several power domains carry `cxcs` lists, `usb30_gdsc` is forced `ALWAYS_ON` with an inline resume workaround comment, `venus_core0_gdsc` is `HW_CTRL`, and `oxili_gx_gdsc` uses `CLAMP_IO`.
- Risks: again mostly maintenance/data consistency risk. The clock tree is large, cross-references many external parents (`dsi0pll`, `dsi1pll`, byte clocks, sleep clock), and small index or parent-map mistakes would silently misclock hardware. USB branches also use mixed halt semantics (`SKIP`, `DELAY`, voted), so register semantics matter.
- Study notes: compared with MSM8939, this file is structurally cleaner and more modular: alpha PLLs, exported divider HWS, BLSP2 support, USB3-specific sources, and a fuller camera/media power-domain model. The critical reading path is `PLL source -> parent map/freq table -> RCG source -> branch gate -> clock ID/GDSC/reset entry`.
