# Research: sources/bpf-next/drivers/clk/visconti/pll.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/pll.c`
Programmable PLL core for Visconti. `struct visconti_pll` wraps a register base, spinlock, copied rate table, and onecell provider context; rate calculation and lookup are table-driven rather than formula-driven. Enable/disable sequences manipulate `PLL_CONF_REG`, `PLL_CTRL_REG`, bypass, and microsecond delays, while `set_rate` writes frac/int/refdiv/postdiv registers from the selected rate-table entry. Risks/study notes: `memcmp()` in `visconti_get_pll_rate_from_data()` compares all fields except the leading `rate`, which is compact but layout-sensitive; `kmemdup_array()` failure only triggers `WARN` and does not abort cleanly before later use.
