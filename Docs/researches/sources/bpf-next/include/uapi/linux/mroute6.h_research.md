# Research: sources/bpf-next/include/uapi/linux/mroute6.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mroute6.h`
- Purpose: IPv6 multicast routing counterpart to `mroute.h`, with MIF/MFC control, per-interface bitsets, and kernel-to-router messages over raw IPv6 sockets.
- Important symbols/deps: Defines `mif6ctl`, `mf6cctl`, `sioc_sg_req6`, `sioc_mif_req6`, `mrt6msg`, `if_set`, and `IP6MRA_CREPORT_*`.
- Integration/risk/study notes: Uses `sockaddr_in6`-based control structs and a payload-oriented `mrt6msg` designed to ride over raw IPv6 sockets after IPv6 headers are stripped; `IF_COPY`/`IF_ZERO` macros rely on `bcopy`/`bzero`, a legacy userspace assumption worth noting.
