# Research: sources/bpf-next/drivers/misc/sgi-xp/xpnet.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpnet.c`
- Purpose: virtual Ethernet-like driver layered on XPC, using cross-partition messages to move either embedded packet bytes or remote DMA pointers.
- Important symbols: wire format `struct xpnet_message`; channel sizing macros `XPNET_MSG_SIZE`, `XPNET_MSG_NENTRIES`; broadcast tracking `xpnet_broadcast_partitions`; send refcount cookie `struct xpnet_pending_msg`; netdev `xpnet_device`.
- Core flow: `xpnet_dev_open()` calls `xpc_connect()` on `XPC_NET_CHANNEL`; connection callback updates broadcast reachability and handles received packets; `xpnet_dev_hard_start_xmit()` packages an skb into an `xpnet_message` and sends with `xpc_send_notify()`.
- Dependencies: Linux netdevice/etherdevice APIs, XPC APIs (`xpc_connect`, `xpc_send_notify`, `xpc_received`, `xp_remote_memcpy`), UV-only enablement through `is_uv_system()`.
- Integration role: exposes one network device `xp0`, encodes destination partition into MAC bytes, and turns XPC channels into L2-like point-to-point or broadcast delivery.
- Risks: `XPNET_VALID_MSG(_m)` is brittle because it validates `_m->version` but hardcodes `msg->magic`; this works only where the local variable is literally named `msg`. Broadcast bitmap access during TX is not locked, relying on bitmap primitives and benign races. Receive-side remote copy error handling explicitly notes awkward skb cleanup.
- Study notes: compare the two data paths: embedded small packets (`XPNET_VERSION_EMBED`) versus remote-copy packets (`buf_pa`/`size`). The lifetime model for sent skbs is driven entirely by `xpnet_pending_msg.use_count` and send completion callbacks.
