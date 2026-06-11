# Research: sources/bpf-next/drivers/clk/versatile/clk-icst.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/clk-icst.c`
Generic ICST clock wrapper bridging ARM reference-board VCO registers into common clk operations. `struct clk_icst` stores a regmap, VCO/lock register offsets, cloned ICST parameters, cached rate, and `enum icst_control_type`; `vco_get()`/`vco_set()` encode several board-specific register layouts, while `icst_recalc_rate()`, `icst_determine_rate()`, and `icst_set_rate()` delegate math to `icst.c`. The OF path (`of_syscon_icst_setup`) binds specific compatibles to parameter sets and control types, gets the parent syscon regmap, and registers a simple DT clock provider. Risks/study notes: several control types have special rounding/clamping rules, the Integrator/AP system-rate clamp appears to set `5000000` for the upper limit branch even though the comment says 50 MHz, and `name = kasprintf("%pOFP", np)` is never freed on success.
