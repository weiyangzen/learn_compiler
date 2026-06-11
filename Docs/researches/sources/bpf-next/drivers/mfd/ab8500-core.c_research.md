# Research: sources/bpf-next/drivers/mfd/ab8500-core.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/ab8500-core.c`
- Purpose: central MFD/IRQ core for the ST-Ericsson AB8500 family (AB8500/8505/9540/8540), accessed through PRCMU-backed register operations.
- Important symbols: `ab8500_prcmu_read()` / `write()` / `write_masked()` provide the transport; `ab8500_ops` is registered into the ABX500 helper layer; `ab8500_irq_chip`, `ab8500_hierarchical_irq()`, and related latch helpers implement nested interrupt dispatch; version-specific `mfd_cell` arrays choose children per silicon family; sysfs attributes expose chip ID, switch-off, turn-on, and `dbbrstn` state.
- Dependencies: PRCMU ABB accessors, `abx500-core`, IRQ domains, `mfd_add_devices()`, platform IRQ resources, device-tree compatible strings for child matching.
- Integration role: this file is the parent for most AB8500-family function drivers, translating register I/O and latch/mask IRQ hardware into common Linux abstractions.
- Risks: global override state (`turn_on_stat_mask` / `turn_on_stat_set`) is process-wide; error handling after some `mfd_add_devices()` calls and sysfs group creation can leave partial state; `ab8500_irq_set_type()` ignores the requested type even though GPIO rising/falling sharing is encoded in masking logic.
- Study notes: interrupt-register layout differs significantly by chip revision; early AB8500 silicon lacks some interrupt registers; AB9540 has a charger-detect workaround that rewrites the interpreted turn-on reason.
