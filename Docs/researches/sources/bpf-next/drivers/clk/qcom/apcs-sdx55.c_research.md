# Research: sources/bpf-next/drivers/clk/qcom/apcs-sdx55.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apcs-sdx55.c`
Purpose: SDX55/SDX65 APCS CPU mux/divider driver with PLL rate-change protection and an added power-domain attachment workaround for CPU0.

Important symbols/configuration:
- Parent map `apcs_mux_clk_parent_map[] = { 0, 1, 5 }` with parents `"ref"`, `"aux"`, `"pll"`.
- `a7cc_notifier_cb()` switches to a safe setting on `PRE_RATE_CHANGE` via `mux_div_set_src_div(md, 1, 2)`.
- Probe sets up `clk_regmap_mux_div` at offset `0x8`, registers a notifier on the `"pll"` parent, exposes the OF clock provider, then attaches CPU0 to its PM domain with `PD_FLAG_ATTACH_POWER_ON`.

Dependencies/integration:
- Requires parent regmap and a `"pll"` clock from the parent device.
- Uses `get_cpu_device(0)` and generic PM domain APIs in addition to clock APIs.
- Designed for platforms lacking a dedicated CPU driver / hardware-specific cpufreq driver, per the in-file comment.

Risks:
- PM-domain attach is bolted into a clock driver because no better owner exists; this is practical but cross-subsystem coupling.
- The driver name string is `"qcom-sdx55-acps-clk"` while the file and description say APCS; the visible typo can complicate matching/log search.
- Remove path detaches the CPU PM domain unconditionally; probe failure paths before attach are handled, but attach ownership is still non-obvious.

Study notes:
- This driver combines clock-safety logic and a platform workaround.
- The comment around PM-domain attach is important context: this file owns more than just clock registration because of a platform integration gap.
