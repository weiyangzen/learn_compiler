# Research: sources/bpf-next/drivers/clk/tegra/cvb.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tegra/cvb.c`
- Implements CVB-to-OPP translation for Tegra: it computes voltages from polynomial CVB coefficients, rounds/clamps them to rail constraints, and publishes/removes operating points via the OPP library.
- Key routines are `get_cvb_voltage()`, `round_cvb_voltage()`, `build_opp_table()`, `tegra_cvb_add_opp_table()`, and `tegra_cvb_remove_opp_table()`; matching is by `speedo_id` and `process_id`, and table walking stops at `MAX_DVFS_FREQS`, `freq == 0`, or `freq > max_freq`.
- Dependencies are Linux OPP APIs and the table/schema from `cvb.h`; visible risk is that `round_cvb_voltage()` behaves oddly if `align->step_uv == 0` because it substitutes `1000` for the divisor but still multiplies by `align->step_uv`, so callers likely must provide a nonzero step.
