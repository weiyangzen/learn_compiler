# Research: sources/bpf-next/drivers/counter/ti-eqep.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/ti-eqep.c`
Purpose: TI eQEP position counter driver with function switching, direction, enable/ceiling controls, and overflow/underflow/direction-change events. Important symbols are dual regmaps (`regmap32`, `regmap16`), count/function/action callbacks, event configuration and validation, position extensions, static QEPA/QEPB signals and synapses, and threaded IRQ handler `ti_eqep_irq_handler()`. Dependencies include MMIO-regmap split at different register widths, runtime PM, clock enable, and Counter core/chrdev events. Integration role: exposes one position count with configurable quadrature/direction/up/down modes and event delivery through generic Counter event machinery. Risks/study notes: probe uses raw `counter_add()`/`counter_unregister()` rather than devm add, so teardown is manual; action semantics depend on `QDECCTL_XCR` in up/down modes, which is easy to miss when mapping signal behavior.
