# Research: sources/bpf-next/include/uapi/linux/route.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/route.h`
- Purpose: legacy IPv4 routing ioctl ABI for `SIOCADDRT`/`SIOCDELRT`.
- Important symbols/config: `struct rtentry` plus route flags `RTF_*` such as `RTF_GATEWAY`, `RTF_HOST`, `RTF_MTU`, `RTF_REJECT`.
- Dependencies/integration: uses `struct sockaddr` from `linux/if.h`; this sits beside older socket-ioctl route management, distinct from rtnetlink.
- Risks: highly legacy ABI with padding members and an overloaded `rt_mtu`/`rt_mss` compatibility alias; field sizes are architecture-dependent (`unsigned long`, pointers), so this is fragile across compat layers.
- Study notes: useful mainly for understanding historical route configuration; modern tooling usually prefers netlink in `rtnetlink.h`.
