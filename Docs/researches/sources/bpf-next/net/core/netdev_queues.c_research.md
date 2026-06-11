# Research: sources/bpf-next/net/core/netdev_queues.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netdev_queues.c`
- Purpose: queue-management helpers around DMA-device lookup, queue creation eligibility, lease eligibility, and queue busy checks.
- Important symbols: `netdev_queue_get_dma_dev()` follows RX lease indirection to the physical queue and driver callback `ndo_queue_get_dma_dev`; `netdev_can_create_queue()` restricts creation to virtual devices with queue ops; `netdev_can_lease_queue()` restricts lease sources to present physical devices; `netdev_queue_busy()` blocks AF_XDP, leasing, or memory-provider conflicts.
- Dependencies/config: relies on `queue_mgmt_ops`, RX lease helpers from `netdev_rx_queue.h`, and AF_XDP pool queries from `xdp_sock_drv.h`.
- Integration role: shared policy layer used by netlink queue creation and DMA-buf binding paths.
- Risks: semantic dependence on “virtual device has no `dev.parent`” is simple but easy to misuse elsewhere; TX queues are treated as non-leasable by construction.
- Study notes: this is the policy companion to the mechanics implemented in `netdev_rx_queue.c` and surfaced by `netdev-genl.c`.
