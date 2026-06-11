# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun8i-mbus.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun8i-mbus.c`
Builds the MBUS clock as a composite clock with mux, divider, and gate components (`struct clk_mux`, `struct clk_divider`, `struct clk_gate`) all sharing one register and one spinlock. The clock is marked `CLK_IS_CRITICAL`, parents come directly from DT, and registration happens in early init via `CLK_OF_DECLARE`. Integration role is the memory-bus root clock; visible study notes are the hand-built composite assembly and the explicit TODO noting leakiness on composite-clock unregister failure paths.
