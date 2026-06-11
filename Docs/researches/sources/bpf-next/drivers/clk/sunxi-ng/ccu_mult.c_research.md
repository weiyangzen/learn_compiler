# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mult.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mult.c`
Purpose: generic multiplier clock ops with optional mux, gate, and fractional exact-rate handling. Important symbols/config: `_ccu_mult` search state, `ccu_mult_recalc_rate()`, `ccu_mult_set_rate()`, and fractional fast-paths via `ccu_frac_helper_*`. Dependencies/integration: used for simple N-style PLLs and clocks built with `ccu_mult_ops`. Risks/study notes: multiplier selection is simple clamping rather than exhaustive search, so parent choice matters more than local tuning for final rate quality.
