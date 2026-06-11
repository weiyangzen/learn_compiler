# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm7150.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm7150.c`
- Purpose: SM7150 display clock controller with dual DSI byte/pixel paths, DP link/pixel clocks, sleep/XO source clocks, one Fabia PLL, one GDSC, and one reset.
- Important symbols/configuration: `dispcc_pll0_config` is the 860 MHz Fabia setup; `dispcc_mdss_mdp_clk_src` and `dispcc_mdss_rot_clk_src` provide broad performance tables spanning GPLL0 and PLL outputs; `dispcc_sleep_clk_src` and `dispcc_xo_clk_src` are registered as sources, while only XO is forced on in probe.
- Dependencies: DT index-based parents include AO TCXO, chip sleep clock, GCC display GPLL0, DSI PHY outputs, and DP PHY outputs; uses `clk_fabia_pll_configure`, `regmap_update_bits`, `qcom_branch_set_clk_en`, and the common QCOM CC probe helpers.
- Integration role: bridges the SM7150 display subsystem to the common clock framework and explicitly enables hardware clock gating for DSI/MDP blocks before final registration.
- Risks and study notes: `dispcc_mdss_rscc_ahb_clk` uses `parent_names` rather than `parent_hws`, unlike almost every other branch in the file, so it depends on name-based resolution order; probe mutates hardware state (`0x8000` gating bits, `0x605c` XO enable) outside the formal clock objects, which is relevant when comparing runtime behavior against the declared topology.
