# Research: sources/bpf-next/drivers/clk/qcom/dispcc-glymur.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-glymur.c`
Purpose: display clock controller driver for Glymur. It is structurally similar to Eliza but targets a newer block layout with different PLL type/configuration, extra standalone PHY parents, DPIN divider clocks, and a somewhat different exported clock set.

Important symbols/configuration:
- External parent enums include standalone PHY PLL link/VCO-div clocks in addition to DP/DSI inputs and sleep/TCXO.
- Two Taycan EKO T PLLs are defined: `disp_cc_pll0` (~257.142858 MHz config) and `disp_cc_pll1` (600 MHz config).
- Parent maps expand DP pixel and link selection to cover standalone PHY resources.
- Several RCGs set `.hw_clk_ctrl = true` (`disp_cc_mdss_ahb_clk_src`, `disp_cc_mdss_mdp_clk_src`), indicating hardware-controlled gating/handshake semantics.
- New divider/branch pairs such as `disp_cc_mdss_dptx[0-3]_link_dpin_div_clk_src` and corresponding `..._link_dpin_clk` expose additional DPIN interface clocks.
- Two GDSCs, three resets, critical CBCRs, regmap config, PLL list, and `disp_cc_glymur_desc` drive registration via `qcom_cc_probe()`.

Dependencies/integration:
- Same core infrastructure as Eliza: common probe path, PLL/RCG/branch/divider/GDSC/reset helpers, and DT binding `qcom,glymur-dispcc.h`.
- `.use_rpm = true` again routes probe through runtime PM handling in `common.c`.
- The `disp_cc_glymur_clocks[]` table is the binding-to-clock ABI surface.

Risks:
- Some RCGs have no explicit `freq_tbl` even though they use mux/divider-style ops; rate behavior then depends entirely on generic ops and parent programming visible elsewhere.
- The file is large and index-driven; any mismatch between binding IDs and `disp_cc_glymur_clocks[]` order would silently break ABI.
- `max_register = 0x11014` is substantially larger than Eliza’s space, so accidental off-by-one register definitions could be harder to spot.

Study notes:
- Compared with Eliza, the most visible architectural differences are the Taycan PLL type, extra standalone PHY parents, and the DP link-DPIN clock branches.
- This is another good example of the QCOM pattern: almost all hardware description is static C data, with probe reduced to a single `qcom_cc_probe()` call.
