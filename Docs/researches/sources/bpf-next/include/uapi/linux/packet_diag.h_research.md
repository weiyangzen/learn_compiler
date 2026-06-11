# Research: sources/bpf-next/include/uapi/linux/packet_diag.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/packet_diag.h`
Purpose: netlink socket-diagnostics ABI for `AF_PACKET` sockets. It defines request/response structs (`packet_diag_req`, `packet_diag_msg`), show flags (`PACKET_SHOW_*`), per-attribute payload structs like `packet_diag_info`, `packet_diag_mclist`, and `packet_diag_ring`, and a compact attribute enum. Risks/study: userspace must request only the data it can parse via `pdiag_show`, and ring/filter/fanout information is optional and shape-dependent on attribute presence.
