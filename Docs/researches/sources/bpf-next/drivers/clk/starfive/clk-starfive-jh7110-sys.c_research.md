# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-sys.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-sys.c`
- Purpose: central JH7110 system clock controller plus shared reset auxiliary-device plumbing.
- Important symbols/configuration: `jh7110_sysclk_data[]` is the main topology; `jh7110_reset_controller_register()` builds auxiliary reset devices; `jh7110_pll0_clk_notifier_cb()` temporarily switches `cpu_root` to `osc` before PLL0 rate changes; probe optionally uses real PLL providers or fixed-factor fallbacks.
- Dependencies/integration: depends on JH7110 PLL provider if present, generic JH71x0 ops, auxiliary bus, and reset driver side using the exported auxiliary devices.
- Risks/study notes: the PLL notifier is a key integration safeguard for CPU stability during PLL0 changes; probe mixes `clk_get()`/provider fallback paths, so ownership/lifetime of `pllclk` and `original_clk` deserves review; this file is the integration hub for ISP/VOUT/STG/AON external parent names.
