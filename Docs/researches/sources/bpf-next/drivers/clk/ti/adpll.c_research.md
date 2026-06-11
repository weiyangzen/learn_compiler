# Research: sources/bpf-next/drivers/clk/ti/adpll.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/adpll.c`
- Implements a device-tree-driven dm814x ADPLL driver that creates a composite internal clock tree around a DCO, N2/M2/M3 dividers, bypass muxes, gates, and clock outputs for both ADPLL-S and ADPLL-LJ variants.
- Key machinery includes `struct ti_adpll_data`, the clock index enums, per-variant platform data, helper builders (`ti_adpll_init_divider/mux/gate/fixed_factor/clkout`), DCO ops in `ti_adpll_ops`, child-tree setup in `ti_adpll_init_children_adpll_s/_lj`, and provider registration through `of_clk_add_provider`.
- Dependencies are heavy CCF usage, DT parent/output naming, direct MMIO plus spinlock-protected register access, and TI-specific register conventions; visible risks are that `ti_adpll_prepare()` ignores the return value of `ti_adpll_wait_lock()`, error text in `ti_adpll_init_inputs()` is misleading, and the driver mixes devm-managed registrations with manual lookup/unregister cleanup that needs careful ownership reasoning.
