# Research: sources/bpf-next/drivers/clk/qcom/dispcc0-sa8775p.c

Source group: `group-001128-e8829533cf85`
Grouped report: `Docs/researches/groups/group-001128-e8829533cf85_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc0-sa8775p.c`
- Purpose: first SA8775P display clock-controller instance, matched by `qcom,sa8775p-dispcc0`; it models an MDSS block with two DP outputs, DSI byte/pixel/esc clocks, two PLLs, two GDSCs, and extra observability/monitor clocks.
- Important symbols/config: all exported objects are `mdss_0_*`; the clock tree includes DP crypto source/branch clocks, DP pixel `0..3` branches for `dptx0`, `mdss_0_disp_cc_mdss_pll_lock_monitor_clk`, and `mdss_0_disp_cc_sm_obs_clk` (`BRANCH_HALT_SKIP`); the MDP source table offers `375/500/575/650 MHz`.
- Dependencies: uses the same Qualcomm clock framework pieces plus `qcom,sa8775p-dispcc.h`; runtime PM is required before `qcom_cc_map`, and registration flows through `disp_cc_0_sa8775p_desc`.
- Integration role: exposes a full per-instance clock/reset/power-domain descriptor for MDSS0, configures both Lucid EVO PLLs in `probe`, and keeps sleep/XO clocks enabled via `qcom_branch_set_clk_en`.
- Risks/study notes: this file is heavily duplicated by `dispcc1-sa8775p.c`, so fixes likely need to be mirrored manually. Unlike the SM8550/SM8750/X1E80100 drivers, there is no `DISP_CC_MISC_CMD` clock-gating write in `probe`; that is either a hardware difference or a bring-up choice worth checking. No tests are visible here.
