# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_rdma.c

Source group: `group-002624-a707cbb9c36a`
Grouped report: `Docs/researches/groups/group-002624-a707cbb9c36a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_rdma.c`
- Purpose: glue layer between the Ethernet driver and an external QED RDMA driver (`qedr`), handling device discovery, add/remove/open/close notifications, event queuing, and recovery-sensitive teardown rules.
- Important symbols: global `qedr_drv` stores the registered RDMA backend; `qedr_dev_list` tracks Ethernet devices that support RDMA; `qede_rdma_dev_add()` / `qede_rdma_dev_remove()` synchronize per-device RDMA object lifetime with Ethernet probe/remove and recovery mode.
- Eventing model: each `qede_dev` gets a single-thread workqueue plus a reusable list of `qede_rdma_event_work` nodes created by `qede_rdma_create_wq()`. `qede_rdma_add_event()` uses a `kref`/completion pair to prevent destruction while queueing events and dispatches `QEDE_UP`, `QEDE_DOWN`, `QEDE_CLOSE`, `QEDE_CHANGE_ADDR`, and `QEDE_CHANGE_MTU`.
- Driver registration flow: `qede_rdma_register_driver()` installs the external RDMA backend, backfills existing devices by calling `_qede_rdma_dev_add()`, and immediately opens those whose netdev is both running and operational. `qede_rdma_unregister_driver()` removes all active RDMA objects and clears the backend pointer.
- Recovery behavior: the code distinguishes normal teardown from recovery by the `recovery`/`exp_recovery` flags. During recovery, the RDMA device may be removed early and later suppressed from duplicate removal; new events are also dropped once `exp_recovery` is set.
- Dependencies/integration: depends on `linux/qed/qede_rdma.h` for the external `qedr_driver` API and notification enum, and is invoked from `qede_main.c` during probe/remove, link updates, MAC changes, and MTU changes.
- Risks and study notes: concurrency is the main concern. `qedr_dev_list_lock`, per-device workqueues, and the `kref`-based shutdown gate are the core synchronization pieces to audit if RDMA callbacks race with unload or recovery.
