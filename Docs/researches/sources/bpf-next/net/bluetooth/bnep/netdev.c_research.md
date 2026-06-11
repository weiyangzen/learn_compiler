# Research: sources/bpf-next/net/bluetooth/bnep/netdev.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/netdev.c`
- Purpose: Exposes each BNEP session as a Linux Ethernet-like netdevice and implements TX-side filtering/queueing.
- Important symbols: `bnep_net_xmit`, `bnep_net_set_mc_list`, `bnep_net_proto_filter`, `bnep_net_mc_filter`, `bnep_net_setup`.
- Dependencies: `struct bnep_session` in `netdev_priv`, optional multicast/protocol filter configs, generic Ethernet netdevice helpers.
- Integration role: Network stack entry point for outbound traffic. Applies local filter policy, queues skbs onto the session socket write queue, and programs remote multicast filters using BNEP control frames when local RX mode changes.
- Risks: Actual transport send is deferred to the session kthread; queue backpressure is coarse (`BNEP_TX_QUEUE_LEN`). Multicast filter programming truncates to `BNEP_MAX_MULTICAST_FILTERS` and does not coalesce ranges.
- Study notes: `ndo_set_rx_mode` triggers remote filter updates, which is unusual compared with ordinary hardware netdevices but matches BNEP’s control channel design.
