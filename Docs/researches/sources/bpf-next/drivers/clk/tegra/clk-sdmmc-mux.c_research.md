# Research: sources/bpf-next/drivers/clk/tegra/clk-sdmmc-mux.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-sdmmc-mux.c`
- Purpose: implements a Tegra SDMMC clock that combines parent muxing, fractional divider behavior, and delegated gate control in one `clk_ops`.
- Important symbols: `DIV_MASK` uses bits 7:0, `MUX_SHIFT` is 29, `SDMMC_MUL` is `2`. Parent selection is encoded through two lookup tables, `mux_lj_idx` and `mux_non_lj_idx`, chosen by whether the divider field is zero.
- Core behavior: `clk_sdmmc_mux_get_parent()` decodes the hardware mux value back to a logical parent index; `set_parent()` re-encodes it; `recalc_rate()` computes `parent_rate * 2 / (div + 2)` with rounding; `determine_rate()` and `set_rate()` use `div_frac_get()` and `TEGRA_DIVIDER_ROUND_UP`.
- Dependencies/integration: uses common clock framework APIs plus Tegra helpers from `clk.h` such as `to_clk_sdmmc_mux()`, `get_reg_bank()`, `tegra_clk_periph_gate_ops`, `periph_clk_enb_refcnt`, and `fence_udelay()`. Registered via `tegra_clk_register_sdmmc_mux_div()`.
- Risks: mux encoding depends on divider state, so parent interpretation changes when `div == 0`; `set_rate()` rewrites the whole register from derived fields rather than preserving unrelated bits; unexpected selector values trigger `WARN`.
- Study notes: this is a hardware-specific variant of a mux/divider clock, not a generic mux. The “low-jitter vs non-low-jitter” parent table split is the key detail.
