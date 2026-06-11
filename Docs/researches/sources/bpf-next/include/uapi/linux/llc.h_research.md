# Research: sources/bpf-next/include/uapi/linux/llc.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/llc.h`
- Purpose: UAPI for IEEE 802.2 LLC sockets.
- Important symbols: `struct sockaddr_llc`, LLC socket options `enum llc_sockopts`, SAP constants `LLC_SAP_*`, and ancillary `struct llc_pktinfo`.
- Dependencies/configuration: depends on `linux/socket.h` and `linux/if.h` for address-family types and `IFHWADDRLEN`.
- Integration role: lets userspace address LLC peers, configure retransmit/timer/window behavior, and exchange ancillary packet metadata.
- Risks: niche protocol surface with many hard-coded maxima; callers must observe exact sockaddr layout/padding for compatibility.
- Study notes: the `sockaddr_llc` shape is the main ABI object; the rest is mostly option numbering and SAP constants.
