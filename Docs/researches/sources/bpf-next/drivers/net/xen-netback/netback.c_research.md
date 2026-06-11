# Research: sources/bpf-next/drivers/net/xen-netback/netback.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/net/xen-netback/netback.c`
- Purpose: core Xen netback backend datapath and module init. It defines module parameters, frontend-TX request ingestion, grant copy/map/unmap handling, zerocopy completion, multicast control, control-ring request handling, and module registration.
- Important symbols/config: module params `separate_tx_rx_irq`, `rx_drain_timeout_msecs`, `rx_stall_timeout_msecs`, `xenvif_max_queues`, `fatal_skb_slots`, `xenvif_hash_cache_size`, `provides_xdp_headroom`; datapath helpers `xenvif_tx_build_gops()`, `xenvif_tx_submit()`, `xenvif_tx_action()`, `xenvif_tx_dealloc_action()`, `xenvif_ctrl_action()`.
- Integration/risk/study notes: this is the backend receive path from guest to host stack; it assembles SKBs from frontend grant refs, optionally preserves GSO/hash metadata, then hands packets to `netif_receive_skb()`. Malformed frontend traffic can call `xenvif_fatal_tx_err()` and permanently disable the VIF. The code is heavily invariant-driven around `pending_ring`, grant handles, and callback chains; error paths are dense and worth tracing with `interface.c` teardown and `common.h` structure layouts.
