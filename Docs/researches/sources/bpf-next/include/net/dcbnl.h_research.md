# Research: sources/bpf-next/include/net/dcbnl.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dcbnl.h`
Purpose: driver-facing API for DCB netlink operations and app/rewrite mappings. Important symbols: `struct dcb_app_type`, helpers like `dcb_setapp()` / `dcb_ieee_setapp()`, mapping structs, notify helpers, and the large `struct dcbnl_rtnl_ops` callback table. Dependencies/integration: connects netdevices to both IEEE 802.1Qaz and older CEE DCB control paths, plus DCBX, buffer management, app trust, and rewrite operations. Risks/study notes: the callback surface is broad and mixes legacy and newer models; drivers typically implement only coherent subsets, so missing-op behavior and per-device policy consistency matter.
