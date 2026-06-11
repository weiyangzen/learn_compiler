# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm8550.c

Source group: `group-001128-e8829533cf85`
Grouped report: `Docs/researches/groups/group-001128-e8829533cf85_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm8550.c`
- Purpose: Qualcomm DISP_CC driver for `qcom,sm8550-dispcc`, with probe-time variants for `qcom,sm8650-dispcc` and `qcom,sar2130p-dispcc`; it defines the display clock tree, reset lines, and two MDSS power domains.
- Important symbols/config: `disp_cc_pll0`/`disp_cc_pll1` use Lucid OLE PLL data; `disp_cc_parent_map_*` and `disp_cc_parent_data_*` encode parent mux topology; `ftbl_disp_cc_mdss_*` tables drive RCG rates for AHB/MDP/byte/pixel/esc/vsync/sleep; `disp_cc_sm8550_clocks`, `disp_cc_sm8550_resets`, `disp_cc_sm8550_gdscs`, and `disp_cc_sm8550_desc` are the exported registration payload.
- Dependencies: built on the Qualcomm common clock framework (`qcom_cc_map`, `qcom_cc_really_probe`, `clk_rcg2`, `clk_branch`, `clk_alpha_pll`, `gdsc`, `qcom_reset_map`) plus DT clock IDs from `qcom,sm8550-dispcc.h`; runtime power is required before touching registers.
- Integration role: the driver registers a platform clock controller, exposes dozens of branch/source clocks for MDSS, DSI, and four DP TX paths, programs PLLs in `probe`, enables MDP clock gating via `DISP_CC_MISC_CMD`, and forces the XO branch on.
- Risks/study notes: variant support mutates shared static objects in `probe` (`lucid_ole_vco`, PLL configs, MDP freq table, one parent pointer), so behavior is partly data-driven at runtime rather than compile-time. The `sm8650` path rewires `disp_cc_mdss_dptx1_usb_router_link_intf_clk` to `dptx1`’s divider, while the default initializer points at `dptx0`; that difference is worth tracing carefully when comparing variants. No tests are visible here.
