# Research: sources/bpf-next/include/uapi/linux/mroute.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mroute.h`
- Purpose: IPv4 multicast routing UAPI: legacy setsockopt/ioctl commands, VIF/MFC control structs, counters, IGMP upcalls, and netlink table/vif/cache-report attributes.
- Important symbols/deps: Core structs are `vifctl`, `mfcctl`, `sioc_sg_req`, `sioc_vif_req`, and `igmpmsg`; commands span `MRT_INIT` through `MRT_FLUSH`; netlink attrs are `IPMRA_*`.
- Integration/risk/study notes: This header mixes old BSD-compatible socket control ABI with newer netlink schema; `vifbitmap_t` width and `MAXVIFS=32` are baked into userspace expectations; study control-plane paths separately from notification/report attributes.
