# Research: sources/bpf-next/drivers/clk/qcom/gcc-sdm660.c

Source group: `group-001147-dbc714056203`
Grouped report: `Docs/researches/groups/group-001147-dbc714056203_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sdm660.c`
Purpose: Qualcomm GCC driver for SDM630/SDM660. It declares the SoC clock tree, reset lines, and GDSCs, then registers them through the common QCOM clock-controller path.

Important symbols/configuration:
- Root sources are `xo`, `gpll0/gpll1/gpll4`, plus `gpll0_early_div` and `gpll1_early_div`; these feed most downstream RCGs.
- The file is dominated by `parent_map`/`clk_parent_data` arrays and `freq_tbl` tables, then `clk_rcg2` sources for BLSP I2C/SPI/UART, GP clocks, HMSS, PDM, QSPI, SDCC, UFS, and USB.
- Consumer-visible gates are `clk_branch` instances such as `gcc_blsp*`, `gcc_sdcc*`, `gcc_ufs_*`, `gcc_usb*`, with many using `CLK_SET_RATE_PARENT`.
- Power/reset description lives in `gcc_sdm660_gdscs[]`, `gcc_sdm660_resets[]`, `gcc_sdm660_regmap_config`, and `gcc_sdm660_desc`.
- Probe path uses `qcom_cc_map()`, sets `HMSS_AHB_CLK_SLEEP_ENA` via `regmap_update_bits(regmap, 0x52008, BIT(21), BIT(21))`, then calls `qcom_cc_really_probe()`.

Dependencies/integration role:
- Depends on the Linux common clock framework and QCOM helpers from `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`, and `reset.h`.
- DT integration is through `qcom,gcc-sdm630` / `qcom,gcc-sdm660` compatibles and numeric IDs from `dt-bindings/clock/qcom,gcc-sdm660.h`.
- `gcc_sdm660_clocks[]` is the ABI bridge from DT clock IDs to concrete `clk_regmap` objects.

Risks:
- Large volume of hand-coded register offsets and near-duplicated BLSP/UFS/USB definitions makes copy/paste mistakes easy.
- Several clocks are marked `CLK_IS_CRITICAL` or `CLK_IGNORE_UNUSED`; changing these is high-risk because comments already note crash sensitivity for MMSS.
- Fractional rates in `freq_tbl` entries and special halt modes (`BRANCH_HALT_SKIP`, `BRANCH_HALT_DELAY`, `BRANCH_VOTED`) mean refactors must preserve exact hardware semantics.

Study notes:
- Read this as a pattern: PLL/root sources -> parent maps -> RCG source clocks -> branch gates -> GDSCs/resets -> `qcom_cc_desc` -> probe.
- BLSP blocks are repetitive and good anchors for understanding how one source/gate pair scales across many peripherals.
- The file is data-heavy; behavior is mostly in framework ops selected per clock (`clk_rcg2_ops`, `clk_rcg2_floor_ops`, `clk_branch2_ops`, PLL ops).
