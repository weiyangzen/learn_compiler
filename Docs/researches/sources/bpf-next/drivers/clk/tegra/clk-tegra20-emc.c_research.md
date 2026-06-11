# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra20-emc.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra20-emc.c`
- Purpose: Tegra20-style EMC clock driver with simple mux/divider programming and a callback-based rate-rounding policy.
- Important symbols: EMC source/divider bit masks, `MC_EMC_SAME_FREQ`, `USE_PLLM_UD`, parent list `{"pll_m","pll_c","pll_p","clk_m"}`, and per-clock state `mc_same_freq` / `want_low_jitter`.
- Core behavior: `recalc_rate()` computes `ceil(parent_rate * 2 / (div + 2))`; `set_parent()`, `set_rate()`, and `set_rate_and_parent()` program source and divisor directly and optionally assert `USE_PLLM_UD` when using `pll_m` with divider zero in low-jitter mode. `determine_rate()` delegates policy to a platform callback `round_cb`, then finds a parent/divider pair that exactly reproduces the rounded EMC rate.
- Dependencies/integration: uses `div_frac_get()`, standard CCF registration, and exposes callback hooks through `tegra20_clk_set_emc_round_callback()` and `tegra20_clk_prepare_emc_mc_same_freq()`.
- Risks: the driver is unusable for rate selection until `round_cb` is installed; `determine_rate()` requires an exact representable result after callback rounding; `mc_same_freq` and low-jitter behavior are sideband state, not encoded in CCF rate constraints.
- Study notes: compared with Tegra124 EMC, this version is much simpler: no DT timing tables, no external EMC callback pair, and no staged timing transitions.
