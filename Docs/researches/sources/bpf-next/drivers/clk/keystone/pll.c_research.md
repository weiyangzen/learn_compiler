# Research: sources/bpf-next/drivers/clk/keystone/pll.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/keystone/pll.c`
- Keystone PLL support centered on recalc-only frequency computation from multiplier, divider, and optional post-divider registers; also contains simple DT-instantiated divider and mux helpers for child clocks.
- Integration is via several `CLK_OF_DECLARE` compat strings (`pll-clock`, `main-pll-clock`, `pll-divider-clock`, `pll-mux-clock`); main study notes are the split between “main PLL” and normal PLL register layouts, the lack of set_rate/enable ops, and the helper’s mixed error-return style that falls back to `NULL` in one path.
