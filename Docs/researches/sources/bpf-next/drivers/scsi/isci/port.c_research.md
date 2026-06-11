# Research: sources/bpf-next/drivers/scsi/isci/port.c

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/port.c`
- Purpose: implements the `isci_port` state machine, PHY membership rules, link up/down handling, port task-scheduler control, and the dummy RNC/task workaround used to keep SCU scheduling fair.
- Important symbols: `sci_port_start()`, `sci_port_stop()`, `sci_port_add_phy()`, `sci_port_remove_phy()`, `sci_port_link_up()`, `sci_port_link_down()`, `sci_port_hard_reset()`, `isci_port_perform_hard_reset()`, `sci_port_state_table`, and helper masks like `active_phy_mask` / `enabled_phy_mask`.
- Hardware/config details: programs MMIO through `writel()`/`readl()` into `viit_registers`, `port_task_scheduler_registers`, `port_pe_configuration_register`, and PHY link-layer registers; builds a dummy `scu_remote_node_context` and `scu_task_context` using reserved tag/RNI state.
- Dependencies: tightly coupled to `port.h`, PHY helpers (`sci_phy_*`), controller helpers (`sci_controller_post_request`, tag/RNI allocators), libsas (`sas_notify_*`, `sas_phy_disconnected`), timers, wait queues, and Linux locking primitives.
- Integration role: this is the bridge between SCU hardware/link events and libsas-visible port behavior. It also coordinates with `remote_device.c` by maintaining `remote_dev_list`, request counts, and hang-detection programming shared by SATA devices.
- Risks: many transitions depend on exact state ordering and timer callbacks; dummy-resource lifetime is subtle; reset completion can synthesize deferred link-down events; address handling differs for SATA vs SSP; APC mode rewrites PE config registers on deactivate; several paths depend on `scic_lock`/wait queue discipline to avoid races.
- Study notes: trace `SCI_PORT_STOPPED -> SCI_PORT_READY -> SCI_PORT_SUB_WAITING/OPERATIONAL/CONFIGURING`, then the hard-reset path and the dummy RNC/task lifecycle. The “ready” superstate handling via `ready_exit` is central to understanding teardown behavior.
