# Research: sources/bpf-next/include/uapi/linux/inet_diag.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/inet_diag.h`
- Purpose: netlink/socket-diagnostic UAPI for querying inet sockets and optional protocol-specific stats.
- Important symbols: socket ID `inet_diag_sockid`; request structs `inet_diag_req`, `inet_diag_req_v2`, `inet_diag_req_raw`; bytecode filter structs/enums; response `inet_diag_msg`; extension enums `INET_DIAG_*`; extra info structs `inet_diag_meminfo`, `inet_diag_sockopt`, `tcpvegas_info`, `tcp_dctcp_info`, `tcp_bbr_info`, `tcp_cc_info`.
- Dependencies/integration: uses netlink sock_diag infrastructure; shared by tools like `ss` and diagnostic agents.
- Risks: legacy `inet_diag_req` and newer v2 coexist; `idiag_ext` is only 8 bits, so some extensions are response-only or requested via aliasing. Bytecode filters are custom and forward-jump based, so malformed programs are easy to misbuild.
- Study notes: understand it as three layers: query key, optional kernel-side filtering, extension-specific payloads.
