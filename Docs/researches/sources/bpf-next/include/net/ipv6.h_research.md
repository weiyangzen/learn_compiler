# Research: sources/bpf-next/include/net/ipv6.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ipv6.h`
Primary IPv6 core header: protocol constants, address classification/manipulation helpers, tx option/flowlabel structs, flowlabel/socket option APIs, fragmentation helpers, statistics macros, socket/output/input prototypes, extension-header parsing, and many small inline policy helpers. Dependencies are broad: IPv6 UAPI types, SNMP, flow dissector, sockets, netns hashing, and optional CONFIG_IPV6 code paths; integration role is foundational across virtually all IPv6 receive/transmit, routing, socket, and stats code. Risks are numerous because many helpers encode protocol semantics and performance assumptions (unaligned 64-bit fast paths, flowlabel policy, RA acceptance, extension-header limits); study address helper invariants, txoptions refcounting, flowlabel ownership, and `ip6_make_flowlabel`/`ipv6_find_hdr` behavior carefully.
