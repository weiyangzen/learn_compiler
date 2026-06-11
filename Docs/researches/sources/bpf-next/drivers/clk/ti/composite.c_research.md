# Research: sources/bpf-next/drivers/clk/ti/composite.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/composite.c`
Purpose: support for `ti,composite-clock` assembly from separately declared gate/divider/mux component nodes. `component_clk` entries are staged globally by `ti_clk_add_component()`, `_register_composite()` waits until all referenced components exist, then registers a CCF composite clock with TI mux/divider/gate ops. Integration role: component-producing files like `divider.c`, `mux.c`, and `gate.c` feed the pool; composite nodes consume those pieces later via OF phandles. Dependencies are shared TI ops and the retry-init framework from `clk.c`. Risks/study notes: component ownership is destructive because successful composite registration deletes and frees component entries; duplicate component types on one composite are fatal; determine/set rate on the composite divider wrapper intentionally return `-EINVAL`, so composite clocks are effectively non-programmable through that layer.
