# Research: sources/bpf-next/include/uapi/linux/xdp_diag.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/xdp_diag.h`
Purpose: sock_diag-like interface for XDP sockets. Important symbols are request/response structs, `XDP_SHOW_*` query flags, diag attribute enum, and payload structs for info, ring config, UMEM, and stats. Depends on `linux/types.h`; integration role is netlink diagnostics and observability for AF_XDP. Risk/study note: show-mask driven extensibility means consumers should tolerate partial attribute sets.
