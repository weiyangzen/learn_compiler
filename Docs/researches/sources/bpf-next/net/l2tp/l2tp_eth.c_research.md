# Research: sources/bpf-next/net/l2tp/l2tp_eth.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_eth.c`
- Purpose: L2TPv3 Ethernet pseudowire implementation that exposes a `net_device` per session.
- Important symbols: `struct l2tp_eth` ties `netdev_priv()` to the session; `struct l2tp_eth_sess` stores the RCU-protected device pointer in session private data; `l2tp_eth_create()` creates both session and netdevice; `l2tp_eth_dev_recv()` injects decapsulated Ethernet frames into the stack; `l2tp_eth_delete()` unregisters the device when the session closes.
- Dependencies: depends on `l2tp_core.h`, netdevice APIs, RTNL/RCU, Ethernet helpers, and the netlink pseudowire registration API.
- Integration role: registers itself through `l2tp_nl_register_ops(L2TP_PWTYPE_ETH, ...)`, so session creation is driven by `l2tp_netlink.c` but dataplane TX/RX is handled here with core helpers.
- Risks: lifetime coupling between session and netdevice is delicate; the code intentionally registers the session before publishing `spriv->dev` under RTNL to avoid delete races; MTU/headroom calculation depends on underlay socket/IP overhead and can fall back conservatively.
- Study notes: key flow is `l2tp_eth_create()` -> `l2tp_session_register()` -> `register_netdevice()`. RX path uses `dev_forward_skb()`, TX path uses `l2tp_xmit_skb()`.
