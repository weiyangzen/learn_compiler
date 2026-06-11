# Research: sources/bpf-next/include/linux/qed/qede_rdma.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qed/qede_rdma.h`
Bridge header between the QEDE Ethernet driver and a separate `qedr` RDMA driver. Key ABI is `enum qede_rdma_event`, async carrier `struct qede_rdma_event_work`, callback vtable `struct qedr_driver`, and the `qede_rdma_register_driver()`/`unregister_driver()` hooks; integration is config-gated by `CONFIG_QED_RDMA`, with no-op stubs when disabled, so callback ordering/lifetime and config-dependent silent behavior are the main risks.
