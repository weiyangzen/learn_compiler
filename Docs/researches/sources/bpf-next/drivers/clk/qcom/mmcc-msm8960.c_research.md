# Research: sources/bpf-next/drivers/clk/qcom/mmcc-msm8960.c

Source group: `group-001158-99e6efd8b08c`
Grouped report: `Docs/researches/groups/group-001158-99e6efd8b08c_research.md`

## `sources/bpf-next/drivers/clk/qcom/mmcc-msm8960.c`
Purpose: MMCC driver for MSM8960 and APQ8064-era multimedia subsystems. It exposes a shared clock/reset implementation with runtime selection between `mmcc_msm8960_desc` and `mmcc_apq8064_desc`, plus APQ8064-specific PLL15 and extra clock/reset coverage.

Important symbols/configuration: legacy `clk_rcg`, `clk_dyn_rcg`, and `clk_branch` types dominate here instead of `clk_rcg2`. `pll2` and `pll15` are the local PLLs; `pll15` is configured in probe through `clk_pll_configure_sr()`. The custom `struct clk_pix_rdi` with `pix_rdi_set_parent()` / `pix_rdi_get_parent()` is the most distinctive logic: it handles a two-stage glitch-free mux for CSI PIX/RDI paths by temporarily enabling all three CSI parent clocks and sequencing the mux writes with `udelay(1)`. APQ8064 probe-time mutation swaps `gfx3d_src` to `clk_tbl_gfx3d_8064`, changes parent maps to PLL15, and replaces its init data.

Dependencies/integration role: integrates with Qualcomm common clock helpers and DT binding IDs from `qcom,mmcc-msm8960.h` / reset bindings. It wires display, CSI/DSI, JPEG, VFE/VPE, VCAP, graphics, and video codec blocks into CCF. The two descriptor tables are the externally relevant registration surfaces for the two compatible strings.

Risks: this file mutates global clock structures during probe for APQ8064, so behavior depends on one-time initialization assumptions and would be fragile if reused in a more dynamic multi-instance context. The `clk_pix_rdi` switching path is subtle and timing-sensitive: mux ordering, parent enable sequencing, and the hard-coded `udelay(1)` are all hardware assumptions. There are also many shared halt registers/bits and mixed legacy clock types, which increases copy/paste and bitfield drift risk.

Study notes: focus first on the custom PIX/RDI mux implementation and on the APQ8064 override path, since those are the non-boilerplate parts. After that, the rest of the file mostly follows a repeated pattern of source clock definition, branch gate, registration table entry, and reset-map entry. Comparing `mmcc_msm8960_clks[]` vs `mmcc_apq8064_clks[]` is the fastest way to see SoC-surface differences.
