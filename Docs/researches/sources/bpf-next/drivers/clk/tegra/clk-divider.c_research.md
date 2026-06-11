# Research: sources/bpf-next/drivers/clk/tegra/clk-divider.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-divider.c`
Implements Tegra fractional divider clocks and a special memory-controller divider helper. The main object is `struct tegra_clk_frac_div`; ops derive divider values with `div_frac_get()`, program UART-specific enable semantics (`PERIPH_CLK_UART_DIV_ENB`), optionally force PLL-out override bits, and restore divider context after resume. Visible risk: `get_div()` converts negative `div_frac_get()` errors into `0`, but callers check for `< 0`, so invalid-divider cases are silently flattened into a zero-divider path instead of propagating errors.
