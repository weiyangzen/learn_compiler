# Research: sources/bpf-next/drivers/net/xen-netback/interface.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/net/xen-netback/interface.c`
- Purpose: netdevice-facing shell for Xen netback VIFs. It wires `net_device_ops`/`ethtool_ops`, allocates/registers `struct xenvif`, manages queue lifecycle, IRQ/NAPI enable/disable, carrier state, MTU/features, and stats aggregation.
- Important symbols: `xenvif_alloc()`, `xenvif_init_queue()`, `xenvif_connect_ctrl()/xenvif_connect_data()`, `xenvif_disconnect_*()`, `xenvif_start_xmit()`, `xenvif_select_queue()`, `xenvif_skb_zerocopy_prepare()/complete()`, `xenvif_stats[]`. Queue setup depends on grant-table page pools, per-queue kthreads, and Xen late-EOI IRQ handlers.
- Integration/risk/study notes: TX from the host stack is enqueued onto `queue->rx_queue` for guest delivery; frontend-to-host traffic is handled by NAPI polling via `xenvif_poll()` calling `xenvif_tx_action()`. Concurrency is central: `READ_ONCE(vif->num_queues)`, RCU-protected queue access, and stop ordering around `inflight_packets` avoid teardown deadlocks. Study with `netback.c`/`rx.c` to follow the actual data path after enqueue.
