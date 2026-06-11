# Research: sources/bpf-next/net/can/j1939/main.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/main.c`
- Purpose: core J1939/CAN bridge. It registers a broad CAN RX filter on each participating CAN netdevice, converts CAN frames into J1939 metadata, dispatches into address-claim/transport/simple/socket layers, and converts outgoing J1939 skbs back into CAN frames.
- Important symbols: `j1939_can_recv()` is the low-level ingress callback; `j1939_send_one()` performs final CAN ID/header construction and calls `can_send()`. `j1939_priv_create()`, `j1939_netdev_start()`, and `j1939_netdev_stop()` manage per-netdevice `j1939_priv` lifetime through `can_ml_priv->j1939_priv`.
- RX integration: `j1939_can_recv()` clones the skb, strips the CAN header, trims payload to DLC, populates `j1939_sk_buff_cb` (priority, SA, PGN, DA, locality flags), then calls `j1939_ac_recv()`, `j1939_tp_recv()`, `j1939_simple_recv()`, and `j1939_sk_recv()`.
- Netdevice lifecycle: a mutex (`j1939_netdev_lock`) serializes creation/lookup/removal of per-device private state. RX registration holds an extra `priv` ref, and final teardown is deferred through `rx_kref` plus `__j1939_rx_release()`.
- Outgoing path: `j1939_send_one()` sanitizes PGN/priority, invokes `j1939_ac_fixup()` for NAME/address resolution, rebuilds a `struct can_frame`, encodes 29-bit J1939 CAN ID fields, pads to 8 bytes, and transmits with loopback.
- Risks/study notes: receive-side clone-and-trim is central because upper J1939 layers operate on payload-only skbs. The ownership/refcount story around `j1939_priv`, RX unregister, and socket destruction is subtle and explicitly documented.
