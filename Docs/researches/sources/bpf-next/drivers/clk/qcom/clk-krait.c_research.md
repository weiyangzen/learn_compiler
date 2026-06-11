# Research: sources/bpf-next/drivers/clk/qcom/clk-krait.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-krait.c`
- Supplies Krait-specific mux and divider ops using L2 indirect registers instead of regmap, including a documented APQ/IPQ8064 mux erratum workaround.
- Key functions are `__krait_mux_set_sel()`, `krait_mux_set_parent()`, and the div2-only `krait_div2_*` helpers; exported ops are `krait_mux_clk_ops` and `krait_div2_clk_ops`.
- Risks/study notes: mux writes are skipped while the CPU clock is off and only cached in software state; divider programming effectively only supports the divide-by-2 path even though hardware encodes more divisors; there is no explicit error handling around the indirect accessor calls.
