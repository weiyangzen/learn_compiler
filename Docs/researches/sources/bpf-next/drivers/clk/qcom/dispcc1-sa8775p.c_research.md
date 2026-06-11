# Research: sources/bpf-next/drivers/clk/qcom/dispcc1-sa8775p.c

Source group: `group-001128-e8829533cf85`
Grouped report: `Docs/researches/groups/group-001128-e8829533cf85_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc1-sa8775p.c`
- Purpose: second SA8775P display clock-controller instance, matched by `qcom,sa8775p-dispcc1`; functionally mirrors the `dispcc0` driver with `mdss_1_*` naming.
- Important symbols/config: all per-instance symbols are `mdss_1_*`; exported clocks/reset/GDSC tables are structurally the same as instance 0, including DP crypto clocks, `dptx0` pixel `0..3`, `mdss_1_disp_cc_mdss_pll_lock_monitor_clk`, and `mdss_1_disp_cc_sm_obs_clk`; the sleep parent data object is named `disp_cc_1_parent_data_7_ao` but points to `DT_SLEEP_CLK`.
- Dependencies: same common Qualcomm clock-controller stack and `qcom,sa8775p-dispcc.h` binding; probe uses PM runtime, `qcom_cc_map`, two Lucid EVO PLL configure calls, and `qcom_cc_really_probe`.
- Integration role: publishes the MDSS1 clock/reset/power-domain topology and forces sleep/XO branches on before handing control to the common registration helper.
- Risks/study notes: the near byte-for-byte duplication with `dispcc0-sa8775p.c` creates maintenance risk if later edits land in only one instance. The `*_7_ao` naming for a sleep-clock parent is mildly misleading during audits. As with instance 0, there is no visible `DISP_CC_MISC_CMD` gating step and no tests in the prompt.
