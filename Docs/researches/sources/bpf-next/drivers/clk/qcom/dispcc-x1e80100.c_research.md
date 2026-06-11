# Research: sources/bpf-next/drivers/clk/qcom/dispcc-x1e80100.c

Source group: `group-001128-e8829533cf85`
Grouped report: `Docs/researches/groups/group-001128-e8829533cf85_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-x1e80100.c`
- Purpose: DISP_CC driver for `qcom,x1e80100-dispcc`; structurally close to the SM8550-family layout, with two PLLs, four DP TX blocks, DSI byte/pixel/esc clocks, resets, and two GDSCs.
- Important symbols/config: `disp_cc_pll0`/`pll1` use `CLK_ALPHA_PLL_TYPE_LUCID_OLE` register descriptions and `clk_alpha_pll_reset_lucid_ole_ops`; reset map adds three per-branch ARES bits for USB-router link interfaces; GDSCs include explicit wait values and omit `POLL_CFG_GDSCR`; driver init uses `subsys_initcall`/`module_exit` instead of `module_platform_driver`.
- Dependencies: Qualcomm common clock primitives, DT IDs from `qcom,x1e80100-dispcc.h`, regmap, PM runtime, and the common descriptor path through `qcom_cc_map`/`qcom_cc_really_probe`.
- Integration role: registers early in boot, configures both PLLs in `probe`, enables the shared MDP gating bit at `DISP_CC_MISC_CMD`, and forces sleep/XO branches on before handing the descriptor to the common probe helper.
- Risks/study notes: the PLL setup mixes `lucid_ole` naming and ops with `clk_lucid_evo_pll_configure()`, which is a notable detail to verify against sibling drivers. Registration timing differs from the other files because of `subsys_initcall`, so probe ordering may matter during bring-up. No tests are visible here.
