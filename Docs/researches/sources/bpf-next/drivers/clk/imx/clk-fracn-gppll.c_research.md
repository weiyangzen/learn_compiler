# Research: sources/bpf-next/drivers/clk/imx/clk-fracn-gppll.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-fracn-gppll.c`
Purpose: generalized fractional/integer GPPLL driver backed by explicit rate tables and hardware programming sequences. Important symbols are `struct clk_fracn_gppll`, exported tables `imx_fracn_gppll` / `imx_fracn_gppll_integer`, and constructors `imx_clk_fracn_gppll*()`.
Dependencies/integration: used by newer i.MX SoCs; relies on read/poll/write MMIO, `FIELD_GET/PREP`, and table-driven exact operating points. `determine_rate` chooses the nearest supported table entry not exceeding the request.
Risks/study notes: `clk_fracn_gppll_set_rate()` does not null-check `imx_get_pll_settings()` before dereferencing, so callers must request only table-supported rates. Recalc falls back to formula math if no table match is found, which may differ slightly from nominal rounded rates.
