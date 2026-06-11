# Research: sources/bpf-next/net/ipv6/raw.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/raw.c`
- Purpose: full IPv6 raw socket implementation, including demux, send/receive paths, socket options, procfs, and protocol registration.
- Important symbols/config: exported hash table `raw_v6_hashinfo`; matching helper `raw_v6_match()`; receive path `rawv6_rcv()`; send path `rawv6_sendmsg()`. `rawv6_prot` and `inet6_sockraw_ops` define the socket behavior.
- Integration role: inbound packets are demultiplexed by `ipv6_raw_deliver()`/`raw6_local_deliver()`, cloned per matching socket, optionally filtered for ICMPv6/MH, and queued after checksum/XFRM handling. Outbound sends support both header-included (`IPV6_HDRINCL`) and kernel-built IPv6 headers, with flowlabel/options parsing and route lookup.
- Dependencies: large slice of IPv6 core: routing, extension-header handling, xfrm, multicast routing ioctls, procfs, raw socket generic helpers, optional MIPv6 filter callback.
- Risks/study notes: checksum handling is subtle and split across receive and corked send paths (`rawv6_push_pending_frames()`). Binding rules enforce IPv6-only semantics and scope-id requirements for scoped addresses. This file is a major integration point between socket API behavior and IPv6 packet construction.
