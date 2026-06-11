# Research: sources/bpf-next/drivers/clk/qcom/gcc-glymur.c

Source group: `group-001130-527a53c551e4`
Grouped report: `Docs/researches/groups/group-001130-527a53c551e4_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-glymur.c`

Purpose: Linux Common Clock Framework driver for the Qualcomm Glymur Global Clock Controller. It statically describes the SoC clock tree, reset lines, and GDSC power domains, then exposes them through `qcom_cc_probe()` for the DT compatible `"qcom,glymur-gcc"`.

Important symbols/configuration:
- Local DT parent indexes (`DT_*`) and logical parent IDs (`P_*`) define the wiring between external inputs, PLLs, PHY clocks, and muxes.
- Root clock sources are the fixed alpha PLLs `gcc_gpll0/1/4/5/7/8/9/14`, with postdiv outputs for `gpll0` and `gpll14`.
- Large families of `parent_map`/`clk_parent_data` tables drive `clk_regmap_mux`, `clk_regmap_phy_mux`, and `clk_rcg2` instances for PCIe, UFS, USB2/3/4, SDCC, PDM, and QUPv3 serial/QSPI blocks.
- Branch clocks (`struct clk_branch`) are the consumer-visible gates; many point at a `*_clk_src` RCG/mux and use varied halt policies such as `BRANCH_HALT`, `BRANCH_HALT_VOTED`, `BRANCH_HALT_SKIP`, and `BRANCH_HALT_DELAY`.
- Power/reset description is embedded via `gcc_glymur_gdscs[]` and `gcc_glymur_resets[]`; integration tables `gcc_glymur_clocks[]`, `gcc_glymur_gdscs[]`, and `gcc_glymur_resets[]` are keyed by IDs from `dt-bindings/clock/qcom,glymur-gcc.h`.
- `gcc_dfs_clocks[]` opts many QUPv3 RCGs into DFS support; `gcc_glymur_critical_cbcrs[]` marks a few always-important CBCRs; `clk_glymur_regs_configure()` force-enables mem core for the UFS ICE core branch.

Dependencies:
- Kernel CCF/QCOM clock infrastructure: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, `reset.h`.
- Device-tree ABI from `dt-bindings/clock/qcom,glymur-gcc.h`.
- Runtime registration path is entirely through `qcom_cc_probe()` with `qcom_cc_desc`/`qcom_cc_driver_data`.

Integration role:
- This file is the SoC-specific data source for Glymur GCC. Other drivers consume its exported clock/reset/power-domain IDs through DT bindings; this driver itself does not contain policy logic beyond registration and one small reg configuration hook.

Risks:
- The file is almost entirely hand-maintained register offsets, bit positions, parent maps, and array index mappings; any mismatch silently breaks clock routing or reset/power sequencing.
- Many clocks have near-duplicate definitions across PCIe/USB/QUPv3 instances, so copy/paste drift is a real maintenance hazard.
- Mixed halt checks and RO divider/mux topologies mean debugging enable failures requires understanding which branches are vote-based, skip halt polling, or depend on external PHY-provided clocks.
- Fractional-looking `F(...)` entries such as `4.5`/`2.5` in USB3 master tables rely on QCOM RCG helper encoding semantics; changes to those helpers would be high risk.

Study notes:
- Read this file as layered data: PLLs -> parent maps -> muxes/RCGs/dividers -> branch gates -> exported arrays.
- For any clock ID, trace from `gcc_glymur_clocks[]` entry back to its `*_clk_src` and then to its `parent_map` to reconstruct the actual source options.
- USB4/PCIe integration is the densest area: several PCIe pipe clocks are sourced through USB4 PHY muxes, so subsystem boundaries are not cleanly separated here.
- The probe path is intentionally minimal: `gcc_glymur_probe()` just hands the descriptor to the shared Qualcomm clock driver core.
