# Research: sources/bpf-next/drivers/net/wan/lapbether.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/lapbether.c`
- Purpose: pseudo-network driver that runs LAPB/X.25 semantics over Ethernet frames (`ETH_P_DEC`), auto-creating one `lapb%d` device per Ethernet device.
- Important symbols/config: `struct lapbethdev` links the underlying Ethernet device and the pseudo X.25 netdevice; `lapbeth_rcv()` strips a 2-byte length prefix and passes data to LAPB; `lapbeth_data_transmit()` prepends the length prefix and Ethernet header; a netdevice notifier creates/destroys pseudo-devices on Ethernet events.
- Dependencies: LAPB layer, X.25 helpers, packet receive hook for `ETH_P_DEC`, NAPI, notifier chain.
- Integration role: bridges LAPB to arbitrary Ethernet hardware without HDLC hardware, using `lapb_register()` callbacks and dynamic per-underlay pseudo interfaces.
- Risks/study notes: only works in `init_net`. Underlay device type changes are blocked via `NETDEV_PRE_TYPE_CHANGE`. The custom 2-byte payload length prefix is protocol ABI and must match peer behavior.
