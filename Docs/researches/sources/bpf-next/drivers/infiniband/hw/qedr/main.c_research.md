# Research: sources/bpf-next/drivers/infiniband/hw/qedr/main.c

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/main.c`
- **Purpose:** Top-level driver registration/lifecycle for QEDR: sets `ib_device_ops`, allocates CNQ/status-block resources, initializes hardware via QED RDMA ops, wires interrupts, registers with RDMA core, and translates NIC/FW async events into IB events.
- **Important symbols/configuration:** `qedr_dev_ops`, `qedr_roce_dev_ops`, `qedr_iw_dev_ops`, `qedr_register_device`, `qedr_alloc_resources`, `qedr_init_hw`, `qedr_irq_handler`, `qedr_affiliated_event`, `qedr_add/remove/notify`; sysfs attributes `hw_rev` and `hca_type`; `QEDR_WQ_MULTIPLIER_DFT`.
- **Dependencies / integration / risks / study notes:** Depends heavily on `qed_rdma_ops`, CNQ chains/status blocks, MSI-X metadata, and RDMA core registration helpers; it is the bridge between the Ethernet driver (`qede_rdma_register_driver`) and the RDMA provider layer. Study risks around raw FW handles being reinterpreted as CQ/QP pointers or SRQ IDs, and the IRQ/CQ destroy synchronization model (`cnq_notif`, `destroyed`, `synchronize_irq`) because correctness depends on these cross-layer contracts.
