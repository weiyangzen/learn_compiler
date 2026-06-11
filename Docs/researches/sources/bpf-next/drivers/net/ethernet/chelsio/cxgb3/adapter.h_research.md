# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/adapter.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/adapter.h`
- Purpose: central private data structures for the T3 driver, especially adapter, per-port state, SGE queueing, and helper accessors.
- Important symbols/configuration: `struct adapter` aggregates MMIO base, PCI device, params, interrupt stats, T3 modules (`sge`, `mc7`, `mc5`), port netdevs, work items, locks, and debugfs root. `struct port_info` embeds `cphy`, `cmac`, `link_config`, iSCSI config, and qset assignment. `struct sge_fl/rspq/txq/qset/sge` define the driver’s queueing model.
- Dependencies: Linux PCI/net/IRQ/work/timer primitives, `t3cdev.h`, `asm/io.h`, and common Chelsio types.
- Integration role: this is the private state contract used across almost every T3 source file. Inline helpers like `t3_read_reg`, `t3_write_reg`, `adap2pinfo`, `phy2portid`, and `offload_running` are convenience entry points into that state.
- Risks: many counters and queue fields are mutable from IRQ/NAPI/workqueue contexts, so correct lock ownership matters; `phy2portid()` only distinguishes between port 0 and “not port 0”, which assumes `MAX_NPORTS == 2`.
- Study notes: queue structs cleanly separate hardware ring bookkeeping, software descriptors, and telemetry; this is the file to anchor any future SGE or interrupt-flow reading.
