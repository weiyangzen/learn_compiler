# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp_hpc.c

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp_hpc.c`
- Purpose: low-level Hot Plug Controller access layer for IBM hardware. It abstracts ISA, PCI-config-space, and Winnipeg I2C-attached controllers; issues read/write commands; serializes controller access; and runs the polling thread that detects latch/status changes.
- Important symbols/configuration: controller transport helpers `isa_ctrl_*`, `pci_ctrl_*`, `i2c_ctrl_*`; command/index translators `hpc_writecmdtoindex()` and `hpc_readcmdtoindex()`; public APIs `ibmphp_hpc_readslot()`, `ibmphp_hpc_writeslot()`, `ibmphp_lock_operations()`, and poll thread lifecycle helpers. Timeouts are fixed by `CMD_COMPLETE_TOUT_SEC`, `HPC_CTLR_WORKING_TOUT`, and poll cadence macros.
- Dependencies: built on controller metadata from `struct controller`, shared slot list from `ibmphp_slot_head`, and higher-level callbacks such as `ibmphp_do_disable_slot()` and `ibmphp_update_slot_info()`. Uses `ioremap` for Winnipeg register windows and mutex/completion/kthread primitives for concurrency.
- Integration role: this is the hardware-facing engine beneath `ibmphp_core.c`. Core logic asks for “read slot state” or “power slot on”; this file turns that into controller-specific register/I2C transactions and asynchronous polling.
- Risks: concurrency is subtle. There are two mutexes (`sem_hpcaccess` and `operations_mutex`) plus a polling thread; correctness depends on all callers using the same ordering. `ibmphp_hpc_stop_poll_thread()` calls `free_hpc_access()` after only taking `operations_mutex`, which assumes the HPC-access mutex is held by the poll thread or shutdown path and is easy to misuse. Polling logic only partially debounces state transitions and may race with active slot operations.
- Study notes: the important conceptual split is “serialize hardware register access” versus “serialize high-level state transitions.” Also note the `READ_ALLSTAT` fast path updates the live `slot` object in place, whereas other reads can return into caller-owned temporaries.
