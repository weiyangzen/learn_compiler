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

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8450.c`
Purpose: GCC driver for SM8450, with in-file variant support for `qcom,sm8475-gcc`. Like SM8350, it describes clock, reset, and power-domain topology, but also patches parts of that topology at probe time for the SM8475 derivative.

Important symbols/configuration:
- Base PLLs are `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll9`; SM8475 adds optional `sm8475_gcc_gpll2` and `sm8475_gcc_gpll3`.
- Many `clk_rcg2` sources set `hw_clk_ctrl = true`, indicating hardware clock control support is part of this generation’s model.
- Variant-specific init data and parent maps (`sm8475_gcc_*_init`, `sm8475_gcc_parent_map_3`, `sm8475_gcc_parent_data_3`) swap PLL type/ops and expand UFS/SDCC rate options on SM8475.
- `gcc_sm8450_clocks[]` intentionally reserves `SM8475_GCC_GPLL2` and `SM8475_GCC_GPLL3` as `NULL` until probe-time variant detection fills them.
- `gcc_dfs_clocks[]` again targets QUPv3 serial-engine RCG DFS registration.

Dependencies:
- Same Qualcomm/Linux clock stack as SM8350, plus `<linux/of.h>` because probe branches on `of_device_is_compatible()`.
- Device tree ABI from `qcom,gcc-sm8450.h`.
- Uses the same QCOM registration helpers and regmap-based clock operations.

Integration role:
- Exposes the SM8450 GCC clock tree for PCIe, PDM, QUPv3, SDCC, UFS PHY, USB3, camera/display/GPU/video interconnect clocks, resets, and GDSCs.
- Supports two compatibles from one driver: `qcom,gcc-sm8450` and `qcom,sm8475-gcc`.
- Probe registers DFS, mutates selected clock descriptors for SM8475, forces `UFS PHY ICE CORE` memory-on behavior, and enables a fixed set of always-on infrastructure clocks.

Risks:
- Probe mutates global static clock objects and `gcc_sm8450_desc.clks[]` in place for SM8475. If multiple instances or mixed-compatible probing were ever possible, this shared mutable state would be fragile.
- The SM8475 path changes PLL register tables, init ops, parent maps, and freq tables after `qcom_cc_map()` and DFS registration; ordering is worth scrutinizing when debugging variant-specific rate issues.
- Large repeated QUPv3 and branch tables carry the same copy/paste risk as SM8350.
- `gcc_sm8450_clocks[]` mixes always-valid entries with late-bound variant slots, so dt-binding index correctness is critical.

Study notes:
- Compared with SM8350, this file is structurally similar but introduces a clearer “base SoC + derivative patch-up” pattern.
- The most interesting logic is in `gcc_sm8450_probe()`: SM8475 rewires PLL implementations from LUCID_EVO to LUCID_OLE, adds two GPLLs, and upgrades UFS/SDCC source capabilities.
- Power domains are fewer in the visible subset than SM8350: only PCIe 0/1, UFS PHY, and USB30 primary are declared here, with PCIe GDSCs using `PWRSTS_RET_ON` rather than `PWRSTS_OFF_ON`.
