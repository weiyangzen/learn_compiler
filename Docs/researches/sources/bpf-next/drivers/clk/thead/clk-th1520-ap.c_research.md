# Research: sources/bpf-next/drivers/clk/thead/clk-th1520-ap.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/thead/clk-th1520-ap.c`
- Large TH1520 clock controller driver implementing PLLs, muxes, dividers, fixed factors, and gates for AP and VO domains, plus a DVFS-aware `c910` CPU clock scheme that reprograms an alternate parent and keeps `c910_bus_clk` under 750 MHz through a notifier.
- Important symbols are the `ccu_*` types and helpers, `clk_pll_ops`, `ccu_div_ops`, `c910_clk_ops`, the fixed PLL configuration tables (`cpu_pll_cfgs`, `gmac_pll_cfg`, etc.), the static per-domain clock arrays, and `th1520_ap_platdata` / `th1520_vo_platdata` that drive probe-time registration.
- Dependencies are dt-bindings, regmap MMIO, generic `clk_mux_ops`/`clk_gate_ops`, and notifier support; visible risks are hardcoded PLL assumptions (`REFDIV=1`, table-driven nearest-rate selection only), minimal error checking around many `clk_set_rate/clk_set_parent` paths, and a lot of static topology encoded in C that must stay aligned with dt-binding IDs and register layouts.
