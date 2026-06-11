# Research: sources/bpf-next/include/net/udp.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/udp.h`

- Purpose: major internal UDP header covering hash-table structures, checksum helpers, socket init, lookup APIs, segmentation helpers, stats macros, and many core declarations.
- Important symbols/configuration: `udp_skb_cb`, `udp_hslot` / `udp_hslot_main` / `udp_table`, config split for `CONFIG_BASE_SMALL` hash4 support, sysctl externs, checksum helpers, `udp_lib_init_sock()`, `udp_flow_src_port()`, receive scratch caching (`udp_dev_scratch`), stats macros, and receive segmentation helpers `udp_rcv_segment()` / `udp_post_segment_fix_csum()`.
- Dependencies: IPv4/IPv6 inet socket types, GSO/GRO, SNMP, seq/proc, poll, indirect call wrappers, per-CPU accounting, many UDPv4/v6 implementation files.
- Integration role: central internal ABI for UDP core and UDP-based tunnels; it defines how sockets are hashed, initialized, checksummed, segmented, and accounted across IPv4/IPv6.
- Risks/study notes: behavior changes materially with `CONFIG_BASE_SMALL` and `CONFIG_IPV6`; `udp_lib_hash()` intentionally `BUG()`s, forcing protocol-specific callers to use real implementations; checksum/segmentation helpers rely on precise SKB checksum states and loopback quirks; `udp_lib_init_sock()` allocates per-node producer queues and can fail early.
