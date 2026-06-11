# Research: sources/bpf-next/drivers/clk/rockchip/clk-half-divider.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-half-divider.c`
- Purpose: composite-clock helper with a custom “half divider” formula where effective divisor is `(2 * val + 3) / 2`.
- Important symbols: `_is_best_half_div()`, `clk_half_divider_recalc_rate()`, `clk_half_divider_bestdiv()`, `clk_half_divider_set_rate()`, and registration API `rockchip_clk_register_halfdiv()`.
- Dependencies/config: CCF composite helpers, optional mux/gate pieces, raw MMIO divider programming, caller-provided lock.
- Integration role: lets Rockchip SoC tables instantiate branches whose hardware divider does not match the standard integer-divider model.
- Risks: arithmetic is specialized and easy to misunderstand; best-div search mixes parent-rate retuning and custom rounding policy. Error cleanup in registration only frees `gate`/`mux`, not `div`, after composite registration failure.
- Study notes: the code supports standard composite topologies but swaps in custom divider ops only for the divider component.
