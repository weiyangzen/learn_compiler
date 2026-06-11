# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8450.c

Source group: `group-001152-49a5b20eca94`
Grouped report: `Docs/researches/groups/group-001152-49a5b20eca94_research.md`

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
