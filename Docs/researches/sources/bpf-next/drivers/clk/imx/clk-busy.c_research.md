# Research: sources/bpf-next/drivers/clk/imx/clk-busy.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-busy.c`
Purpose: wrappers around generic divider and mux clocks that wait on a hardware “busy” bit after rate or parent changes. Important pieces are `clk_busy_wait()`, `struct clk_busy_divider`, `struct clk_busy_mux`, and the exported constructors.
Dependencies/integration: relies on generic `clk_divider_ops`/`clk_mux_ops`, global `imx_ccm_lock`, and a busy status register/bit supplied by SoC code.
Risks/study notes: the wait loop polls for up to 10 ms and returns `-ETIMEDOUT`; callers must handle that. Only set operations are wrapped, so stale hardware state before the call is not validated.
