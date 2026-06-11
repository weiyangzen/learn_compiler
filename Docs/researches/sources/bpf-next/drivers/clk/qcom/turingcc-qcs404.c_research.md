# Research: sources/bpf-next/drivers/clk/qcom/turingcc-qcs404.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/turingcc-qcs404.c`
Purpose: QCS404 Turing subsystem clock-controller driver. It exposes a handful of always-on/Q6-related branch clocks and integrates with runtime PM.

Important symbols/configuration: The visible clocks are `turing_wrapper_aon_cbcr`, `turing_q6ss_ahbm_aon_cbcr`, `turing_q6ss_q6_axim_clk`, `turing_q6ss_ahbs_aon_cbcr`, and `turing_wrapper_qos_ahbs_aon_cbcr`. Some use `clk_branch2_aon_ops`, distinguishing always-on semantics. The regmap range is modest (`max_register = 0x23004`).

Dependencies/integration: Probe mirrors the PM-runtime/PM-clock pattern from other remote-subsystem drivers: enable runtime PM, create PM clock container, add iface clock, resume, then `qcom_cc_probe()`.

Risks: No reset/GDSC logic is present, so power sequencing is entirely delegated to PM runtime and external clocks. Misuse of AON vs non-AON branch ops would affect suspend behavior.

Study notes: This is another good example of a minimal clock controller whose complexity lies more in PM integration than in the clock tree itself.
