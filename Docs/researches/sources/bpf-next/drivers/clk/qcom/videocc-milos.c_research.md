# Research: sources/bpf-next/drivers/clk/qcom/videocc-milos.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-milos.c`
Purpose: Milos video clock controller with one LUCID_OLE PLL, MVS0/MVS0C clocks, sleep/XO sources, resets, and two GDSCs.

Important symbols/configuration: `video_cc_pll0` is configured for 604.8 MHz. Notably, `video_cc_ahb_clk_src` and `video_cc_sleep_clk_src` use AO parents (`DT_BI_TCXO_AO`, `DT_SLEEP_CLK`) while other sources use the normal TCXO parent. `video_cc_mvs0_div_clk_src` and `video_cc_mvs0c_div2_div_clk_src` are read-only dividers. Critical CBCRs are tracked via `video_cc_milos_driver_data`.

Dependencies/integration: Standard QCOM video CC integration with GDSCs, reset maps, RPM backing, and one alpha PLL.

Risks: The mixed AO/non-AO parent usage is intentional but easy to overlook when analyzing always-on behavior. The visible clock catalog is smaller than other video CC drivers, so missing clocks compared with siblings are likely by design, not omission.

Study notes: A good middle ground between simple and complex video CC drivers. The AO parent split is the main architectural detail to remember.
