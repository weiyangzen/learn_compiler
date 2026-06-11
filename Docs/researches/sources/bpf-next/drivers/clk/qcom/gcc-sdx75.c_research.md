# Research: sources/bpf-next/drivers/clk/qcom/gcc-sdx75.c

Source group: `group-001148-10feb17782d2`
Grouped report: `Docs/researches/groups/group-001148-10feb17782d2_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sdx75.c`
- Purpose: Newer SDX75 GCC driver with a broader clock topology than SDX65, including EMAC, multiple PCIe domains, QUPv3 wrapper clocks, SDCC1/2, USB3, resets, and many GDSCs.
- Important symbols/configuration: Multiple PLL roots are declared (`gpll0`, `gpll4`, `gpll5`, `gpll6`, `gpll8`), with `gpll0_out_even` as a derived source. Parent maps are richer and include DT-supplied PHY and EMAC clocks. The file uses both ordinary muxes and `clk_regmap_phy_mux` for pipe clocks. `gcc_qupv3_wrap0_s[0-8]_clk_src` are registered for DFS through `gcc_dfs_clocks[]` and `qcom_cc_register_rcg_dfs()`. Large registration tables are `gcc_sdx75_clocks[]`, `gcc_sdx75_gdscs[]`, and `gcc_sdx75_resets[]`.
- Dependencies: Same Qualcomm clock framework family as SDX65, plus `clk-regmap-phy-mux.h`. External IDs come from `dt-bindings/clock/qcom,sdx75-gcc.h`. The code depends on DT-provided parent clocks for EMAC SGMII and PCIe/USB PHY pipe inputs.
- Integration role: `gcc_sdx75_probe()` maps the register space, registers DFS-capable RCGs, forces two PCIe link clocks always-on with raw register offsets, then registers the whole controller. The descriptor exposes clocks, resets, and ten GDSCs to the generic QCOM CC core.
- Risks: The driver has several nearly duplicated blocks for EMAC0/1 and PCIe root complexes, so copy/paste register or bit mistakes are a primary maintenance hazard. DFS registration means the listed QUPv3 RCGs have extra runtime behavior; missing one from `gcc_dfs_clocks[]` would silently change capability. Halt behavior varies (`BRANCH_HALT`, `_VOTED`, `_DELAY`, `_ENABLE`), so wrong mode selection could break polling or hide enable failures.
- Study notes: This file shows the standard QCOM pattern scaled up: DT-parent enumeration, parent maps, root generators, branch gates, then descriptor arrays. Compare the EMAC clock groups and the three PCIe groups to understand how the same framework models repeated hardware instances.
