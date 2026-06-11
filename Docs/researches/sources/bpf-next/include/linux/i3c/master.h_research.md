# Research: sources/bpf-next/include/linux/i3c/master.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/i3c/master.h`
- Purpose: core public header for Linux I3C master controllers; defines bus/device descriptors, IBI plumbing, controller ops, bus timing/mode constants, and helper APIs used by both the I3C core and host controller drivers.
- Important symbols/config: `struct i3c_bus`, `struct i3c_master_controller`, `struct i3c_dev_desc`, `struct i2c_dev_desc`, `struct i3c_device_ibi_info`, `struct i3c_master_controller_ops`; address constants (`I3C_BROADCAST_ADDR`, `I3C_HOT_JOIN_ADDR`), timing/rate constants, bus modes, address-slot state machine, iteration macros, DMA helper wrapper `struct i3c_dma`.
- Dependencies: pulls in bitops, I2C, I3C CCC/device headers, locks/workqueues, and device-model types; many APIs depend on `struct i3c_xfer`, `struct i3c_ccc_cmd`, `struct i3c_ibi_setup`, and Linux DMA/workqueue primitives defined elsewhere.
- Integration role: this is the contract layer between generic I3C core logic and concrete master drivers; the ops table defines mandatory hooks for bus bring-up, DAA, CCC, I3C/I2C transfers, and optional hooks for IBI/hotjoin/speed control.
- Risks: concurrency is central here (`rw_semaphore` bus lock, `mutex` for IBI state, atomic pending IBI count); incorrect address-slot bookkeeping or bad `reattach_i3c_dev()` handling can corrupt dynamic-address tracking; IBI enable/disable/free ordering is explicitly constrained.
- Study notes: trace the lifecycle around `i3c_master_register()`, `bus_init`, `do_daa`, `i3c_master_add_i3c_dev_locked()`, and IBI request/queue/recycle helpers; note the split between internal descriptors and exposed `struct i3c_device`.
