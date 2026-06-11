# Research: sources/bpf-next/drivers/clk/versatile/clk-sp810.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/clk-sp810.c`
Implements SP810 timer clock muxes exposed as four separate clocks. Each `clk_sp810_timerclken` reads/writes `SCCTRL` bits to choose between two parents, guarded by a spinlock in shared `struct clk_sp810`; the provider returns a timer clock by one-cell index. Integration role: early DT init via `CLK_OF_DECLARE` for `"arm,sp810"`. Risks/study notes: deprecated DTs without `assigned-clock-parents` are force-programmed to the 1 MHz parent before registration, no cleanup exists for the `of_iomap()` or registered clocks, and the generated names depend on a static `instance` counter.
