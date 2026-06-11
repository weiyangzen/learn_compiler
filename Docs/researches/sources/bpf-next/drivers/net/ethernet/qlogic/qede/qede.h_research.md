# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede.h

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede.h`
- Central internal header for the `qede` Ethernet driver. It defines the driver’s main state objects (`qede_dev`, fastpath queues, stats, VLAN bookkeeping, RDMA/PTP/XDP hooks) plus the internal helper prototypes used across `qede_*` compilation units.
- `struct qede_dev` is the key integration object. It holds the `qed_dev` core handle, netdev/pci/devlink objects, the `ops` dispatch table into the lower `qed` layer, queue topology, link/RSS/VLAN state, work items, RDMA/PTP/XDP attachments, and error/dump/coalesce bookkeeping. Most high-level driver behavior is mediated through this structure.
- Queue structures mirror firmware-facing datapath layout. `qede_rx_queue` owns Rx chains, producer addresses, XDP Rx metadata, and TPA aggregation state; `qede_tx_queue` owns Tx PBL state, doorbell address, producer state, and either skb metadata or XDP frame metadata. Macros such as `QEDE_NDEV_TXQ_ID_TO_TXQ()` and `QEDE_RX_QUEUE_IDX()` encode the queue-to-fastpath mapping logic used elsewhere.
- The header also defines statistics schemas (`qede_stats_common`, `qede_stats_bb`, `qede_stats_ah`), feature flags (`QEDE_FLAGS_*`, `QEDE_ERR_*`), default ring sizes, and helper macros for hardware-family checks (`QEDE_IS_BB`, `QEDE_IS_AH`) and queue counts.
- Dependencies are broad: Linux netdev/XDP/bitmap/workqueue APIs, `linux/qed/*` hardware/firmware headers, and optional `CONFIG_RFS_ACCEL` / `CONFIG_DCB` / `CONFIG_QED_RDMA` facilities. `qede_filter.c`, `qede_ethtool.c`, and `qede_dcbnl.c` all lean heavily on the types and prototypes declared here.
- Risks and study notes: this header is a coupling hotspot between netdev code and the lower `qed` core; queue-indexing macros are subtle and worth tracing before changing channel/XDP logic; and many behaviors depend on `edev->ops` being fully populated with the expected backend callbacks.
