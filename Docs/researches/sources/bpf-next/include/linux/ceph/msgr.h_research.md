# Research: sources/bpf-next/include/linux/ceph/msgr.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/msgr.h`
Purpose: wire-ABI definitions for Ceph messenger banners, features, entity names/addresses, tags, connect messages, headers, footers, priorities, and OSD/mon transport constants. It integrates directly with `messenger.h` and on-wire encoding, with notable risks around packed little-endian structs, version drift between `ceph_msg_header_old/header/header2`, and feature negotiation split between v1 and msgr2.
