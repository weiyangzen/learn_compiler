# Research: sources/bpf-next/drivers/clk/qcom/apcs-msm8916.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apcs-msm8916.c`
Purpose: APCS CPU clock mux/divider driver for MSM8916-family systems, sitting on top of a parent regmap and exposing an `a53mux@...` clock.

Important symbols/configuration:
- Parent map `gpll0_a53cc_map[] = { 4, 5 }` and `pdata[]` define `aux` (`gpll0_vote`) and `pll` (`a53pll`) parents.
- `a53cc_notifier_cb()` handles `PRE_RATE_CHANGE` by switching to a safe mux/divider via `mux_div_set_src_div(md, 4, 3)` (comment says 400 MHz safe frequency).
- Probe configures a `clk_regmap_mux_div` at register offset `0x50`, sets `CLK_IS_CRITICAL | CLK_SET_RATE_PARENT`, registers a notifier on the parent PLL clock, then exposes the mux clock via OF.

Dependencies/integration:
- Relies on the parent device exporting a regmap.
- Requires access to the parent clock (`devm_clk_get(parent, NULL)`) so it can register the notifier.
- Uses the shared `clk-regmap-mux-div` implementation.

Risks:
- Safe-rate switching only occurs on `PRE_RATE_CHANGE`; there is no matching explicit restore logic in the notifier, so the normal framework path must complete the retargeting correctly.
- Cleanup depends on `.remove` calling `clk_notifier_unregister()`; failed probe paths are handled, but notifier lifetime is a key correctness point.

Study notes:
- This driver is not the PLL itself; it is the CPU clock selector that protects the CPU while the PLL changes underneath.
- The unique name derived from the parent node avoids collisions across multiple APCS instances.
