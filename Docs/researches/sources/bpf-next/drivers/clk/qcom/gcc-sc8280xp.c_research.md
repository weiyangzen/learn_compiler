# Research: sources/bpf-next/drivers/clk/qcom/gcc-sc8280xp.c

Source group: `group-001146-efe2ee1c51c9`
Grouped report: `Docs/researches/groups/group-001146-efe2ee1c51c9_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sc8280xp.c`

- Purpose: Qualcomm SC8280XP Global Clock Controller driver for the Linux common clock framework. It declares the SoC’s clock tree, reset lines, and power domains for major blocks visible here: PCIe, UFS, USB3/USB4, EMAC, QUPV3 serial engines, SDCC, display/camera/video, GPU, and interconnect-facing fabric clocks.

- Important symbols and configuration:
  - `enum { DT_* }` defines external DT clock indices and is explicitly order-coupled to the binding header; these are used for TCXO, sleep clock, PHY symbol clocks, USB/PCIe pipe clocks, and ref clocks.
  - `enum { P_* }` defines internal parent IDs used by `parent_map` tables; these bridge DT-provided parents, PLL outputs, and intermediate mux/RCG outputs.
  - PLL roots are `gcc_gpll0`, `gcc_gpll2`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll8`, `gcc_gpll9`, plus `gcc_gpll0_out_even` post-divider. These feed most programmable clock generators.
  - Clock topology is built from Qualcomm clock primitives:
    - `clk_rcg2` for programmable rate generators with `freq_tbl` tables.
    - `clk_regmap_mux` and `clk_regmap_phy_mux` for parent selection.
    - `clk_regmap_div` for read-only post-dividers.
    - `clk_branch` for gate/branch clocks, often with `CLK_SET_RATE_PARENT`.
    - `gdsc` for power domains.
  - Notable rate tables include EMAC PTP/RGMII, GP clocks, PCIe aux/rate-change, QUPV3 serial engine clocks, SDCC apps, UFS core/AXI, USB30 master/mock UTMI, and USB4 TMU/master/PCIe pipe sources.
  - `gcc_sc8280xp_clocks[]` is the central ID-to-clock registration table keyed by binding IDs such as `GCC_*`.
  - `gcc_sc8280xp_resets[]` maps reset IDs to register offsets, with some entries also defining `bit` and `udelay` for asserted resets.
  - `gcc_sc8280xp_gdscs[]` registers power domains for PCIe, UFS, USB, EMAC, and MMU/TBU votes.
  - `gcc_dfs_clocks[]` marks QUPV3 serial-engine RCGs for dynamic frequency scaling.
  - `gcc_sc8280xp_regmap_config` fixes 32-bit register access with `max_register = 0xc3014`.
  - `gcc_sc8280xp_probe()` enables runtime PM, maps the controller, forces a small set of clocks always-on with `qcom_branch_set_clk_en()`, registers DFS RCGs, and finally calls `qcom_cc_really_probe()`.

- Dependencies:
  - Linux common clock and platform infrastructure: `clk-provider.h`, `platform_device.h`, `of.h`, `pm_runtime.h`, `regmap.h`.
  - Qualcomm clock controller internals from local headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, `reset.h`.
  - DT ABI constants from `dt-bindings/clock/qcom,gcc-sc8280xp.h`.

- Integration role:
  - Registers as platform driver `gcc-sc8280xp` matched by compatible string `"qcom,gcc-sc8280xp"`.
  - Acts as the provider backing clock, reset, and GDSC references used by other SC8280XP device nodes.
  - Bridges external PHY-derived clocks into the GCC tree via DT-indexed parents, especially for UFS, USB3/USB4, and PCIe pipe/ref clock paths.

- Risks:
  - DT ABI coupling is strict: the `DT_*` enum order must stay synchronized with the binding, and `gcc_sc8280xp_clocks[]` must stay synchronized with `GCC_*` IDs.
  - This file is highly copy-paste-driven; repeated register/bit definitions across PCIe/QUPV3/USB blocks make silent offset or mask mistakes easy.
  - USB4/PCIe pipe paths are graph-heavy, with intermediate gmux/pipegmux/mux sources; parent mistakes would be difficult to diagnose.
  - Probe-time always-on writes are hard-coded register offsets rather than modeled as ordinary clock consumers, so bring-up behavior depends on these explicit side effects.
  - Many branch clocks use `CLK_SET_RATE_PARENT`, so consumer rate changes can propagate upward into shared generators.

- Study notes:
  - Read it in layers: PLL roots, parent maps, programmable sources (`clk_rcg2`/muxes), branch gates, then the registration arrays.
  - The PCIe/UFS/USB sections are good templates for how Qualcomm GCC drivers model external PHY clocks and paired “HW_CTL” gates.
  - For ABI-sensitive review, focus on the three big tables: `gcc_sc8280xp_clocks[]`, `gcc_sc8280xp_resets[]`, and `gcc_sc8280xp_gdscs[]`; they define what other kernel code and DT consumers can reference.
