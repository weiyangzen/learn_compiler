# Research: sources/bpf-next/drivers/clk/clk-xgene.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-xgene.c`
- Purpose: OF-declared clock providers for AppliedMicro X-Gene, covering PLL clocks, PMD fractional-divider clocks, and device clocks with optional gate/reset/divider control.
- Important symbols/configuration: `xgene_clk_pll` decodes two PLL register formats (`PLL_TYPE_PCP`/`PLL_TYPE_SOC`) and two hardware generations; `xgene_clk_pmd` models a small fractional scaler, typically with inverted encoding over a denominator of `2^3`; `xgene_dev_parameters` is populated from DT properties such as `csr-offset`, `enable-mask`, `divider-width`, and optionally two MMIO რესोurces (`csr-reg`, `div-reg` by resource name).
- Dependencies/integration: uses direct MMIO plus `CLK_OF_DECLARE()` rather than managed device probing, registers providers with `of_clk_add_provider()`, and publishes lookup names through `clk_register_clkdev()`.
- Risks: `xgene_register_clk_pll()` and `xgene_register_clk_pmd()` return `NULL` on registration failure instead of an `ERR_PTR`, but callers test only `IS_ERR()`, so failure can be misclassified as success; device-clock rate code does not guard against zero divisors or zero requested rate, so `xgene_clk_recalc_rate()`/`xgene_clk_set_rate()` can divide by zero if hardware or caller supplies zero.
- Study notes: PLL rate calculation is read-only in practice here; PMD clocks are the only fractional scaler, using `freq = parent * scale / denom`; device clocks layer gate/reset sequencing with optional divider control, so they are the main integration point for per-IP DT clock nodes.
