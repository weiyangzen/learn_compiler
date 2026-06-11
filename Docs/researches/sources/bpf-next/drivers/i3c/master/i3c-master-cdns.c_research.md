# Research: sources/bpf-next/drivers/i3c/master/i3c-master-cdns.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/i3c-master-cdns.c`
- Purpose: Cadence I3C master-controller driver with its own retaining-register model, FIFO-driven transfer engine, and IBI/hot-join support.
- Important symbols/config: register blocks for command/data FIFOs, retaining registers `DEV_ID_RR*`, `SIR_MAP` for IBI routing, `cdns_i3c_xfer` queue, and `cdns_i3c_data.thd_delay_ns` for platform timing.
- Dependencies: I3C core/master ops, clocks, MMIO/IRQ helpers, workqueues, and internal FIFO helpers.
- Integration role: implements the master ops for Cadence hardware, registers via `i3c_master_register()`, manages retaining-register slots for both I3C and I2C devices, handles hot-join asynchronously with a work item, and updates bus speed limits after discovering devices.
- Risks: transfer completion depends on `MST_INT_CMDD_EMP` and command-response IDs matching queued commands; DAA preprograms RR slots and then relies on hardware-active bits to infer discovered devices; IBI demux uses separate slot tables guarded by a spinlock and drops data when no pool slot is available.
- Study notes: `prepare_rr0_dev_address()` shows the hardware’s encoded/parity address format; `cdns_i3c_master_bus_init()` is the best entry point for controller bring-up; `SIR_MAP` programming is central to understanding Cadence IBI enable/disable behavior.
