# Research: sources/bpf-next/net/ipv4/arp.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/arp.c`
- Purpose: full IPv4 ARP subsystem: neighbor table definition, ARP request/reply generation and receive processing, proxy ARP, gratuitous ARP handling, ioctl API, `/proc/net/arp`, and device-event integration.
- Important symbols: global `arp_tbl` defines neighbor-table behavior and tuning defaults; `arp_create()`/`arp_xmit()` build and transmit ARP frames; `arp_process()` is the main receive-side state machine; `arp_solicit()` drives neighbor probing; `arp_ioctl()` supports `SIOCSARP`/`SIOCGARP`/`SIOCDARP`; `arp_init()` registers packet handler, proc hooks, sysctl, and netdevice notifier.
- Dependencies: generic neighbor cache, IPv4 routing/address classification, netfilter ARP hooks, per-net procfs, sysctl, and many link-layer variants (Ethernet, FDDI, AX.25, NETROM, IEEE1394, IPGRE, InfiniBand).
- Integration role: ARP is both a protocol handler (`ETH_P_ARP` packet type) and a specialization of the generic neighbour subsystem for AF_INET.
- Behavior/configuration notes: request/reply behavior depends heavily on per-device knobs such as `ARP_IGNORE`, `ARP_ACCEPT`, `ARPFILTER`, `PROXY_ARP`, `PROXY_ARP_PVLAN`, `DROP_GRATUITOUS_ARP`, `ARP_EVICT_NOCARRIER`; proxy and private-VLAN logic are explicit in `arp_fwd_proxy()` and `arp_fwd_pvlan()`.
- Risks: receive policy is intricate and dependent on routing results plus per-interface sysctls; unsolicited/GARP handling and proxy behavior can materially affect security and L2/L3 reachability; hardware-type compatibility exceptions are scattered across send/receive/ioctl code.
- Study notes: `arp_process()` is the core to read slowly; it shows exactly when entries are learned, when replies are generated, and how local/proxy/forwarding paths differ.
