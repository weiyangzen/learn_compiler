# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8350.c

Source group: `group-001152-49a5b20eca94`
Grouped report: `Docs/researches/groups/group-001152-49a5b20eca94_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8350.c`
Purpose: Qualcomm GCC driver for the SM8350 SoC. It statically describes the global clock controller’s PLLs, muxes, RCGs, branch clocks, reset lines, and GDSCs, then registers them through the common QCOM clock-controller framework for `qcom,gcc-sm8350`.

Important symbols/configuration:
- `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll9`, and `gcc_gpll0_out_even` define root PLL sources and one post-divider.
- `gcc_parent_map_*` and `gcc_parent_data_*` encode parent selector values and corresponding firmware or in-driver parents.
- Large sets of `clk_rcg2` objects define programmable sources for GP clocks, PCIe, QUPv3 serial engines, SDCC, UFS, and USB; `freq_tbl` arrays are the rate policy.
- `clk_branch` objects gate the consumer-facing clocks; many external-parent clocks use `BRANCH_HALT_SKIP` or `BRANCH_HALT_DELAY`, indicating polling is unreliable or intentionally skipped.
- `gcc_sm8350_clocks[]`, `gcc_sm8350_gdscs[]`, and `gcc_sm8350_resets[]` are the exported ABI surface keyed by `dt-bindings/clock/qcom,gcc-sm8350.h`.

Dependencies:
- Linux common clock framework and Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `gdsc.h`, and `reset.h`.
- Device tree clock/reset IDs from `qcom,gcc-sm8350.h`.
- Probe path relies on `qcom_cc_map`, `qcom_cc_register_rcg_dfs`, `qcom_branch_set_clk_en`, and `qcom_cc_really_probe`.

Integration role:
- Acts as the single source of truth for GCC register layout and clock topology.
- Publishes clocks, resets, and power domains to other SM8350 drivers.
- Registers DFS support only for the QUPv3 serial-engine RCGs via `gcc_dfs_clocks[]`.
- Probe forces a set of display/camera/GPU/video AHB/XO clocks on and sets `FORCE_MEM_CORE_ON` for the UFS PHY ICE core block.

Risks:
- Extremely table-heavy and repetitive; copy/paste mistakes in offsets, parent maps, or frequency tables are easy to introduce and hard to spot.
- Several branches intentionally avoid halt polling because parents are external; misclassifying a clock here can hide bring-up failures.
- `regmap_update_bits()` directly touches `gcc_ufs_phy_ice_core_clk.halt_reg` bit 14; this is a hardware-specific side effect that is not self-describing beyond the comment.
- Some clocks share source tables across blocks; changing a reused `freq_tbl` affects multiple consumers.

Study notes:
- The dominant pattern is `parent_map` -> `freq_tbl` -> `clk_rcg2 source` -> `clk_branch consumer`.
- QUPv3 wrappers 0/1/2 are the densest repeated structure; they are good anchors for understanding how serial-engine clocks are modeled.
- GDSCs here include PCIe, UFS card/PHY, USB, plus several votable MMNOC TBU domains; resets also include both block BCRs and a few clock-assert reset entries with `.bit`/`.udelay`.
