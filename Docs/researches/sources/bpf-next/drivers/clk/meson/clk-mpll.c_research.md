# Research: sources/bpf-next/drivers/clk/meson/clk-mpll.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-mpll.c`
- Purpose: implements Meson MPLL clocks, which derive output rate from an integer divider `n2` plus a fractional SDM term.
- Important symbols/config: math helpers `rate_from_params` and `params_from_rate`; CCF ops `mpll_recalc_rate`, `mpll_determine_rate`, `mpll_set_rate`, `mpll_init`; exported `meson_clk_mpll_ops` and `_ro_ops`.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, `regmap_multi_reg_write`, and flags declared in `clk-mpll.h`.
- Integration role: reusable shared implementation for SoC files like `g12a.c`, where each MPLL instance contributes custom bitfield locations and optional init sequences.
- Risks: valid `n2` is clamped to `[4, 511]`; out-of-range requests are approximated rather than rejected in parameter synthesis. `mpll_init` also unconditionally enables SDM and optionally spread spectrum/misc bits, so initialization has side effects beyond simple registration.
- Study notes: the rate formula is explicit in the file comment and code. This clock type is more specialized than the generic PLL path because it manages fractional division rather than multiplier-based synthesis.
