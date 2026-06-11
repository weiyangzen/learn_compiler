# Research: sources/bpf-next/tools/include/uapi/linux/in.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/in.h`
Purpose: IPv4 socket/IP protocol UAPI definitions. Important symbols include the `IPPROTO_*` enum, `struct in_addr`, socket option numbers (`IP_TTL`, `IP_PKTINFO`, multicast/group management options, PMTU modes), multicast request structs, `in_pktinfo`, `sockaddr_in`, and legacy class/address macros; dependencies are `linux/types.h`, `stddef.h`, `libc-compat.h`, `socket.h`, and `asm/byteorder.h`. Integration role: foundational IPv4 ABI used by socket APIs and netfilter/network headers that need protocol/address types. Risks/study notes: much of the file is gated by `__UAPI_DEF_*` compatibility macros, and older classful-address macros remain for ABI completeness, not modern routing logic.
