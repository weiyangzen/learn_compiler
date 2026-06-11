# Research: sources/bpf-next/net/ieee802154/socket.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ieee802154/socket.c`
- Purpose: implements the PF_IEEE802154 socket family for 802.15.4, covering `SOCK_RAW` frame access and `SOCK_DGRAM` MAC-data sockets, plus packet receive demux and module registration.
- Important symbols: `ieee802154_get_dev()` resolves devices by long/short 802.15.4 address; `ieee802154_create()` allocates sockets and selects `ieee802154_raw_prot` or `ieee802154_dgram_prot`; `ieee802154_rcv()` is the packet-type receive hook; `ieee802154_raw_deliver()` and `ieee802154_dgram_deliver()` fan packets out to bound sockets.
- RAW path: global `raw_head`/`raw_lock`; `raw_sendmsg()` transmits full payload directly as `ETH_P_IEEE802154`; `raw_bind()` only pins `sk_bound_dev_if`; `raw_recvmsg()` copies queued skbs unchanged.
- DGRAM path: `struct dgram_sock` stores source/destination addresses and per-socket flags like `want_ack`, `want_lqi`, `secen`, `seclevel`; `dgram_sendmsg()` constructs MAC headers via `wpan_dev_hard_header()` and annotates `ieee802154_mac_cb`; `dgram_recvmsg()` can return source sockaddr and optional LQI control message.
- Configuration/capability behavior: `SOCK_RAW` creation requires `CAP_NET_RAW`; security-related sockopts `WPAN_SECURITY` and `WPAN_SECURITY_LEVEL` require `CAP_NET_ADMIN` or `CAP_NET_RAW`; sockets only work in `init_net` because `ieee802154_create()` rejects other net namespaces.
- Dependencies: Linux socket core (`sock_alloc_send_skb`, `sock_queue_rcv_skb`), netdevice layer, 802.15.4 helpers from `af_ieee802154.h`/`ieee802154_netdev.h`, packet-type receive registration, and generic proto/proto_ops interfaces.
- Integration role: this is the user/kernel boundary for 802.15.4 networking and the ingress distribution point for received `ETH_P_IEEE802154` skbs.
- Risks: namespace restriction is explicit and easy to miss; receive matching for DGRAM is based on device source identity rather than richer endpoint state; raw delivery clones per socket under global read lock, so fanout cost scales with socket count; some functionality is stubbed or limited (`raw_connect()` unsupported, `FIXME: autobind`, socket options for RAW unsupported).
- Study notes: trace the lifecycle through `ieee802154_create() -> proto.hash/init -> sendmsg/recvmsg`, then compare RAW vs DGRAM header handling and option semantics.
