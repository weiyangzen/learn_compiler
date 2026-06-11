# Research: sources/bpf-next/include/uapi/linux/wwan.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/wwan.h`
Purpose: minimal rtnetlink attribute namespace for WWAN links. It exposes `IFLA_WWAN_LINK_ID` and max calculations. No structs or extra dependencies; integration role is link-kind-specific netlink attribute numbering. Risk/study note: intentionally tiny, but attribute IDs are ABI.
