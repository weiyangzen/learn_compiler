# Research: sources/bpf-next/net/bluetooth/6lowpan.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/6lowpan.c`
- Purpose: Bluetooth LE 6LoWPAN network driver bridging IPv6/6LoWPAN packets to L2CAP IPSP channels and exposing a virtual `bt%d` netdevice per HCI device.
- Important symbols: `struct lowpan_peer`, `struct lowpan_btle_dev`, `bt_xmit`, `recv_pkt`, `setup_header`, `chan_ready_cb`, `chan_close_cb`, debugfs controls `6lowpan_enable` and `6lowpan_control`.
- Dependencies: Bluetooth core/L2CAP/HCI, generic 6LoWPAN compression helpers, IPv6 routing/neighbour APIs, netdevice notifier/debugfs infrastructure.
- Integration role: Sits between the Bluetooth L2CAP channel layer and Linux networking stack. It manages peer discovery per HCI device, creates virtual netdevices, compresses outbound IPv6, decompresses inbound 6LoWPAN/IPHC, and handles control-plane connect/disconnect via debugfs.
- Risks: Concurrency is complex: global device list uses RCU plus `devices_lock`; close/remove paths mix L2CAP refs, RCU deletion, workqueues, and notifier-based netdev teardown. Debugfs control parsing preserves historical disconnect address-type quirk explicitly. Multicast send clones per peer and can partially fail.
- Study notes: `lowpan_cb(skb)` stores per-packet routing/channel metadata in `skb->cb`. `setup_header()` selects direct peer vs gateway/nexthop before compression. `disconnect_all_peers()` copies channel refs out under lock to avoid lock-order problems with `l2cap_chan_close()`.
