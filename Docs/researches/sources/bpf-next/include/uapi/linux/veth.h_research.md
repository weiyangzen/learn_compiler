# Research: sources/bpf-next/include/uapi/linux/veth.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/veth.h`
Purpose: tiny UAPI enum for veth link attributes.

- Important symbols: `VETH_INFO_UNSPEC`, `VETH_INFO_PEER`, `VETH_INFO_MAX`.
- Dependencies: none.
- Integration role: likely used as a netlink attribute namespace when describing/configuring a veth peer endpoint.
- Risks: extremely small namespace, so extension is by enum growth; userspace should respect `VETH_INFO_MAX`.
- Study notes: this file is intentionally minimal and schema-like, similar to other rtnetlink attribute headers.
