# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_main.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_main.c`
Purpose: driver entrypoint, PCI probe/remove, interrupt handling, device registration, shared-region setup, paired-netdev handling, and async event dispatch.

Important symbols: `pvrdma_pci_probe()`, `pvrdma_pci_remove()`, `pvrdma_register_device()`, interrupt handlers `pvrdma_intr0_handler()`/`pvrdma_intr1_handler()`/`pvrdma_intrx_handler()`, and the `ib_device_ops` tables. It also exposes sysfs attributes `hca_type`, `hw_rev`, and `board_id`.

Dependencies/integration: ties together PCI/MMIO, DMA-coherent shared structures, ring/page-dir helpers, UAR management, command transport, netdevice notifier flow, and the RDMA core registration path. Runtime pairing with vmxnet3 is done by matching bus/slot and looking up function 0.

Risks/study notes: probe/remove unwind paths are large and order-sensitive. CQ/QP/SRQ event dispatch uses refcounts to tolerate concurrent destruction. The driver refuses unsupported backend versions via `PVRDMA_SUPPORTED()`, so version negotiation is central to bring-up.
