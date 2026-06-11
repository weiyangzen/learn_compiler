# Research: sources/bpf-next/drivers/usb/gadget/function/f_phonet.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_phonet.c`
- Purpose: exposes a USB CDC Phonet function as a Linux `net_device`, translating USB bulk traffic into Phonet sk_buffs and vice versa.
- Main object is `struct f_phonet`: USB function, RX reassembly state (`rx.skb` + lock), backing `net_device`, IN/OUT endpoints, one TX request, and a flexible array of RX requests sized by `phonet_rxq_size` (default `17`).
- USB descriptors define a CDC-like two-interface layout: control interface plus data interface with alt `0` inactive / alt `1` active. Only FS/HS descriptors are present.
- TX path: `pn_net_xmit()` only accepts `ETH_P_PHONET`, uses a single `in_req`, queues it on `in_ep`, and stops the netdev queue until `pn_tx_complete()` updates stats and wakes it again.
- RX path: `pn_rx_submit()` allocates a full page per request; `pn_rx_complete()` reassembles multi-request frames into `fp->rx.skb`, uses page frags, detects last fragment via short packet, and injects finished packets with `netif_rx()`.
- `pn_set_alt()` owns runtime activation: control interface only allows alt `0`; data alt `1` configures/enables endpoints, publishes `port->usb`, marks carrier on, and submits the RX queue. `__pn_reset()` tears all of that down.
- Integration role: couples gadget composite plumbing to Phonet networking via `u_phonet.h`/`u_ether.h`; configfs exposes `ifname`; `gphonet_setup_default()`, `gphonet_register_netdev()`, and `gphonet_cleanup()` provide the netdev lifecycle.
- Risks/study notes: single-request TX and `tx_queue_len = 1` intentionally serialize output; RX fragment handling is subtle and capacity-limited by `MAX_SKB_FRAGS`; binding assumes serialized access to `phonet_opts->bound`; no SuperSpeed descriptors.
