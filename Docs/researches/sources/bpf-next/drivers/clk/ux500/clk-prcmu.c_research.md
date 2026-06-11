# Research: sources/bpf-next/drivers/clk/ux500/clk-prcmu.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/clk-prcmu.c`
Wraps PRCMU-managed clocks and external `clkout` sources into common clock framework objects. `struct clk_prcmu` models clocks controlled through firmware-like APIs (`prcmu_request_clock`, `prcmu_set_clock_rate`, QoS/OPP helpers), while `struct clk_prcmu_clkout` models externally routed clock outputs with source selection and divider state. Multiple `clk_ops` variants encode policy differences: scalable clocks, gate-only clocks, rate-only clocks, and versions that first request APE OPP or APE voltage before enabling. Risks/study notes: registration failure also normalizes to `-ENOMEM`; OPP bookkeeping is stateful and local to the clock instance, so error paths matter; `clkout` IDs are name-derived (`clkout1`/`clkout2`), which is simple but brittle.
