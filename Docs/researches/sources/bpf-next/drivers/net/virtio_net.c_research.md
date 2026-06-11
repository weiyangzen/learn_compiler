# Research: sources/bpf-next/drivers/net/virtio_net.c

Source group: `group-002714-58097b6362e6`
Grouped report: `Docs/researches/groups/group-002714-58097b6362e6_research.md`

## `sources/bpf-next/drivers/net/virtio_net.c`
Purpose: full virtio network driver implementation for Linux netdev, covering probe/remove, virtqueue lifecycle, RX/TX datapaths, control-virtqueue commands, ethtool, RSS, XDP/AF_XDP, queue stats, interrupt moderation, CPU affinity, suspend/resume, and feature negotiation.

Important symbols/configuration:
- Module params: `napi_weight`, `csum`, `gso`, `napi_tx` change poll weight and default offload/NAPI-TX behavior at load time.
- Core state structs: `virtnet_info` is the device-global state; `send_queue` and `receive_queue` hold per-queue virtqueue/NAPI/XDP/stats/coalescing state; `control_buf` backs control-VQ commands.
- Feature/header handling: `virtio_offload_to_feature()`, `guest_offloads[]`, `hdr_len`, `any_header_sg`, `mergeable_rx_bufs`, `big_packets`, RSS fields in `virtnet_info`.
- RX paths split across `receive_small()`, `receive_big()`, `receive_mergeable()`, with XDP variants and XSK-specific paths; TX paths split across `start_xmit()`, `xmit_skb()`, `virtnet_xdp_xmit()`, `virtnet_xsk_xmit()`.
- Queue/control helpers: `virtnet_set_queues()`, `virtnet_send_command[_reply]()`, `virtnet_find_vqs()`, `init_vqs()`, `virtnet_create_page_pools()`, `virtnet_rx_resize()/tx_resize()`.
- Ethtool/stat plumbing: `virtnet_ethtool_ops`, `virtnet_stat_ops`, `virtnet_stats_ctx`, device stats fetch via `VIRTIO_NET_F_DEVICE_STATS`.

Dependencies:
- Linux net core: `net_device`, NAPI, GRO, queue stats, ethtool, XPS, failover.
- Virtio core and virtio-net ABI: feature bits, config space access, virtqueues, control commands, RSS/device-stats/coalescing extensions.
- BPF/XDP/AF_XDP: `bpf_prog_run_xdp`, `xdp_do_redirect`, `xsk_buff_pool`, `xdp_rxq_info`, XDP metadata hooks.
- Memory management/perf helpers: `page_pool`, DMA mapping helpers, EWMA packet sizing, `net_dim` adaptive coalescing.

Integration role:
- Registers `virtio_net_driver` with modern and legacy feature tables.
- Exposes a standard Ethernet `net_device` with ndo/ethtool/stat ops.
- Bridges virtio transport details into Linux networking abstractions, including advanced offloads, RSS/hash reporting, AF_XDP zero-copy, and per-queue hardware/device stats.
- Handles runtime transitions: open/close, queue-count changes, XDP enable/disable, XSK pool bind/unbind, suspend/restore, CPU hotplug affinity rebalance.

Risks:
- High state complexity around XDP/XSK/queue-resize/reset paths; subtle races are possible between NAPI, queue reset, and buffer reclamation.
- Pointer tagging in TX completion (`virtnet_xmit_ptr_pack/unpack`) depends on alignment assumptions.
- Many feature interlocks are enforced at runtime (`GRO_HW` vs XDP, `any_header_sg`, MTU vs non-frag XDP); mis-negotiation or backend bugs can force drops or disable functionality.
- RX buffer management mixes page_pool, page chaining, mergeable buffers, and copied fallback paths; length/headroom accounting is critical and guarded by checks like `check_mergeable_len()`.
- Control-VQ commands are synchronous/spin-waiting and assume responsive hypervisor behavior.

Study notes:
- Read this as layers: probe/features -> queue allocation -> RX/TX fast paths -> XDP/XSK branches -> control plane/ethtool -> PM/hotplug teardown.
- The queue numbering convention is central: `0:rx0 1:tx0 2:rx1 3:tx1 ...`.
- XDP behavior changes queue topology: `xdp_queue_pairs` may reserve extra TX-only queues when capacity allows.
- Device stats support is descriptor-table driven (`virtnet_stat_desc` arrays + `virtnet_stats_ctx`), which is the key to understanding both `ethtool -S` and queue stat exports.
