# Research: sources/bpf-next/drivers/clk/keystone/sci-clk.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/keystone/sci-clk.c`
- TI SCI clock provider that proxies prepare/unprepare, rate, and parent operations to firmware through `ti_sci_clk_ops`; important symbols are `sci_clk_provider`, `sci_clk`, `_sci_clk_build()`, `sci_clk_get()`, and the DT-vs-firmware scanning routines gated by `CONFIG_TI_SCI_CLK_PROBE_FROM_FW`.
- Integration role is dynamic: the provider discovers clocks, synthesizes names like `clk:<dev_id>:<clk_id>`, registers `clk_hw`s with `devm_clk_hw_register()`, and exposes them through an OF provider with 2-cell specifiers; risks/study notes are synthetic parent naming, list/dedup scan complexity, cached determine-rate results, and the fact that parent topology is only modeled inside what firmware reports.
