# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra-fixed.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-fixed.c`
- Purpose: initializes fixed-rate/fixed-factor root clocks derived from the oscillator and restores oscillator control state on resume.
- Important symbols: `OSC_CTRL`, `OSC_CTRL_OSC_FREQ_SHIFT`, `OSC_CTRL_PLL_REF_DIV_SHIFT`, `OSC_CTRL_MASK`, and saved context `osc_ctrl_ctx`.
- Core behavior: `tegra_osc_clk_init()` reads `OSC_CTRL`, resolves the input oscillator frequency from `input_freqs[]`, registers `osc`, `osc_div2`, `osc_div4`, `clk_m`, and `pll_ref`, and optionally returns `osc_freq` and `pll_ref_freq`.
- Dependencies/integration: uses DT-ID mapping through `tegra_lookup_dt_id()` and standard fixed-rate/fixed-factor CCF registration.
- Risks: invalid oscillator index or zero input frequency causes `WARN_ON` and `-EINVAL`; registration exits early if specific DT IDs are absent, so downstream clocks may depend on platform tables being accurate.
- Study notes: `tegra_clk_osc_resume()` rewrites only masked oscillator-control bits, preserving unrelated register state. This file is the base of the Tegra clock tree.
