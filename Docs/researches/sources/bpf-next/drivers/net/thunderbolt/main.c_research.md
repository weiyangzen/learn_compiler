# Research: sources/bpf-next/drivers/net/thunderbolt/main.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/thunderbolt/main.c`
Purpose: Thunderbolt/USB4 network driver implementing the USB4NET/ThunderboltIP control protocol and high-speed DMA data path over Thunderbolt XDomains.

- Important symbols: wire structs (`thunderbolt_ip_*` headers/messages), driver state `struct tbnet`, login/logout request-response helpers, DMA ring management (`tbnet_alloc_rx_buffers`, `tbnet_alloc_tx_buffers`, `tbnet_free_buffers`), NAPI poller `tbnet_poll`, TX path `tbnet_start_xmit`, lifecycle hooks (`tbnet_open/stop/probe/remove/suspend/resume`).
- Dependencies: Thunderbolt/XDomain service APIs, DMA-mapped `tb_ring` rings, NAPI/netdevice APIs, checksum helpers for IPv4/IPv6, tracepoints from `trace.h`, and property directory registration for service discovery.
- Configuration/protocol: module param `e2e` controls advertising/use of end-to-end flow control; property directory exposes `prtcstns` flags like `TBNET_E2E`, `TBNET_MATCH_FRAGS_ID`, `TBNET_64K_FRAMES`; MTU supports up to ~64 KiB minus Ethernet header.
- Integration role: on open, allocates Tx/Rx rings and hop IDs, negotiates with peer via config packets, enables DMA paths after mutual login, fragments large packets into fixed-size Thunderbolt frames, and reassembles them on Rx into GRO-fed skbs.
- Risks: connection state spans delayed work, workqueues, NAPI, DMA rings, and suspend/resume; TX error unwind decrements `tx_ring.cons` by `frame_index`, which is subtle; visible stats are plain fields, not per-CPU/atomic; checksum fixup path handles several protocol cases manually and returns failure on unsupported layouts.
- Study notes: read control plane (`tbnet_login_*`, `tbnet_connected_work`, `tbnet_tear_down`) separately from data plane (`tbnet_poll`, `tbnet_start_xmit`); frame reassembly validation in `tbnet_check_frame()` is key for correctness and error accounting.
