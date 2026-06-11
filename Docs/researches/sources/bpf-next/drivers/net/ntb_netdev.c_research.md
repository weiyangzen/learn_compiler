# Research: sources/bpf-next/drivers/net/ntb_netdev.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ntb_netdev.c`
Implements a network driver over NTB transport queue pairs, mapping each queue to an `ntb_transport_qp` with RX fill/drain, TX completion, link events, and dynamic channel count changes via ethtool. Important symbols are `ntb_netdev_queue`, queue handlers (`ntb_netdev_rx_handler`, `ntb_netdev_tx_handler`, `ntb_netdev_event_handler`), queue stop/wake thresholds (`tx_stop`, `tx_start`, `tx_time`), and channel resize helpers `ntb_inc_channels()` / `ntb_dec_channels()`. Dependencies are PCI/NTB transport APIs, netdevice/ethtool queues, timers, and skbuff allocation. Risks/study notes: stats use legacy direct `ndev->stats` updates, MTU changes can render the device inoperable on allocation/enqueue failure, and queue resizing has careful rollback logic around running state and carrier updates.
