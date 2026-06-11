# Research: sources/bpf-next/drivers/clk/ti/divider.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/divider.c`
Purpose: TI divider-clock implementation for standalone and composite divider nodes. Important logic includes divider/table encoding helpers, rate recalculation, best-divider search with optional `CLK_SET_RATE_PARENT`, hardware programming with optional latch bit, context save/restore, and DT parsing (`ti,dividers`, `ti,min-div`, `ti,max-div`, `ti,index-power-of-two`, `ti,index-starts-at-one`). Integration role: standalone `ti,divider-clock` nodes register directly; `ti,composite-divider-clock` nodes stage a divider component for `composite.c`; `clkctrl.c` also reuses `ti_clk_parse_divider_data()`. Dependencies are TI low-level register access and common CCF divider semantics. Risks/study notes: many behaviors depend on flags rather than explicit per-hardware ops, so wrong DT metadata yields plausible but wrong rates; divider tables are heap-allocated and attached to the clock object, so freeing on failed partial init is important.
