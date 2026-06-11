# Research: sources/bpf-next/drivers/clk/visconti/pll-tmpv770x.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/pll-tmpv770x.c`
TMPV770x-specific PLL topology. It defines per-PLL supported rate tables with the `VISCONTI_PLL_RATE()` macro, then `tmpv770x_setup_plls()` maps the register block, creates a PLL provider, inserts three fixed-rate pseudo-PLLs (`pipll1`, `pidnnpll`, `pietherpll`), and registers programmable PLLs from `pll_info[]`. Integration is early DT init via `CLK_OF_DECLARE("toshiba,tmpv7708-pipllct")`. Study note: only four PLLs are programmable in this file; the others are published as immutable fixed-rate clocks.
