# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm4450.c

Source group: `group-001148-10feb17782d2`
Grouped report: `Docs/researches/groups/group-001148-10feb17782d2_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm4450.c`
- Purpose: GCC driver for SM4450 covering PCIe, UFS PHY, USB3 primary, SDCC, two QUPv3 wrappers, GPU/display/camera/video support clocks, resets, and five GDSCs.
- Important symbols/configuration: The root clock setup is more complex: `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll3`, `gcc_gpll4`, `gcc_gpll9`, `gcc_gpll10`, plus even/odd post-dividers from `gcc_gpll0`. `gcc_gpll3` is special because it uses a runtime `alpha_pll_config` (`gcc_gpll3_config`) and `clk_lucid_evo_pll_configure()` in probe. Many RCGs drive QUPv3 serial engines, SDCC/ICE, UFS PHY buses and symbols, USB3 primary, and video/Venus. The visible registration anchors are `gcc_sm4450_clocks[]`, `gcc_sm4450_gdscs[]`, `gcc_sm4450_resets[]`, `gcc_dfs_clocks[]`, and `gcc_sm4450_desc`.
- Dependencies: Same core Qualcomm clock headers plus `clk-regmap-phy-mux.h`; public IDs come from `dt-bindings/clock/qcom,sm4450-gcc.h`. Some parents are external PHY symbol/pipe clocks delivered through DT indices.
- Integration role: `gcc_sm4450_probe()` maps the controller, programs `gcc_gpll3`, registers DFS for both QUPv3 wrappers, forces memory-core behavior for `gcc_ufs_phy_ice_core_clk`, enables a set of camera/display/GPU/video clocks permanently with direct register writes, sets one extra bit via `regmap_update_bits()`, then probes the controller. Matching is only `"qcom,sm4450-gcc"`.
- Risks: This driver mixes static fixed PLLs with one explicitly configured PLL, so probe ordering matters more than in the SDX files. There are many hardware-control and always-on side effects in probe using literal offsets; those are easy to desynchronize from hardware documentation. Branches marked `BRANCH_HALT_SKIP` or `BRANCH_HALT_DELAY` intentionally weaken status checking, so bring-up bugs may be harder to detect from software alone.
- Study notes: Read this one by subsystem: PLL roots first, then parent maps, then PCIe/UFS/USB/QUPV3/video RCGs and branches. It is a good example of how Qualcomm GCC drivers encode both ordinary peripheral clocks and fabric/interconnect vote clocks in the same descriptor.
