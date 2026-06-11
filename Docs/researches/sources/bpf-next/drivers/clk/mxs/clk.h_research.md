# Research: sources/bpf-next/drivers/clk/mxs/clk.h

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mxs/clk.h`
- Purpose: internal MXS clock helper API and small constructor wrappers around generic CCF registrations.
- Important symbols/configuration: `SET`/`CLR` offsets, `mxs_lock`, `mxs_clk_wait()`, constructors for PLL/ref/div/frac, and inline wrappers for fixed/gate/mux/fixed-factor clocks.
- Dependencies: generic CCF APIs and `spinlock_t`.
- Integration role: common abstraction layer consumed by `clk-imx23.c` and `clk-imx28.c`.
- Risks: helper wrappers bake in policy flags such as `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, and `CLK_GATE_SET_TO_DISABLE`; callers inherit those semantics implicitly.
- Study notes: this header captures the MXS register convention where sideband `SET` and `CLR` addresses live at fixed offsets from the base register.
