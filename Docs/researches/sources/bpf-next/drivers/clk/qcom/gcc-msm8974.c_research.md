# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8974.c

Source group: `group-001139-391053e2c3cf`
Grouped report: `Docs/researches/groups/group-001139-391053e2c3cf_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8974.c`
**Purpose:** Qualcomm GCC driver for `qcom,gcc-msm8226`, `qcom,gcc-msm8974`, and MSM8974 Pro variants. It defines PLLs, RCG2 generators, branch clocks, resets, and one power domain (`usb_hs_hsic_gdsc`) for registration with the Qualcomm common clock controller framework.

**Important symbols/configuration:** `gpll0`, `gpll1`, and optional `gpll4` are the primary PLL roots; `config_noc_clk_src`, `periph_noc_clk_src`, and `system_noc_clk_src` feed many downstream buses. Most functional clocks are `clk_rcg2` plus `clk_branch` pairs for BLSP QUP/UART, CE, GP, PDM, SDCC, TSIF, USB, and interconnect-facing clocks. `gcc_msm8226_clocks` and `gcc_msm8974_clocks` are sparse index tables keyed by DT binding IDs; `gcc_msm8226_resets` is minimal, while `gcc_msm8974_resets` is extensive. Variant hooks are `msm8226_clock_override()` and `msm8974_pro_clock_override()`; the latter swaps SDCC1 to GPLL4-capable parents and enables extra entries such as `GCC_SDCC1_CDCCAL_*`.

**Dependencies/integration role:** Uses Qualcomm clock helpers (`common.h`, `clk-*.h`, `reset.h`, `gdsc.h`) and DT binding enums for clock/reset IDs. Probe registers `xo_board` at 19.2 MHz and a sleep clock, then hands the descriptor to `qcom_cc_probe()`. The driver is the clock/reset/power-domain provider for many peripheral drivers on these SoCs.

**Risks:** `gcc_msm8974_probe()` always calls `qcom_cc_probe(pdev, &gcc_msm8974_desc)` even when the matched data is `&gcc_msm8226_desc`; that visible mismatch suggests MSM8226 could be probed with the wrong clock/reset/regmap descriptor. Variant handling mutates global static structures (`freq_tbl`, parent sets, array slots), so probe order or multi-instance reuse would be brittle. Sparse arrays with `NULL` placeholders and many hand-coded register offsets make binding-index drift and copy/paste mistakes a real maintenance risk.

**Study notes:** This file shows the later Qualcomm pattern compared with MSM8960: `clk_rcg2`/`clk_branch2` are more uniform, clock roots are named around GPLLs, and SoC derivatives are handled by targeted runtime overrides instead of duplicating every definition. For analysis, focus on how `freq_tbl`, `parent_map`, and descriptor arrays cooperate to expose a stable ABI to DT consumers.
