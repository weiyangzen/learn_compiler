# Research: sources/bpf-next/include/net/gtp.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gtp.h`
- Purpose: GTP protocol constants, wire-format structs, and simple device-kind helper.
- Important symbols: control/data port constants, message type constants, `gtp0_header`, `gtp1_header`, `gtp1_header_long`, `gtp_ie`, `gtp_pdu_session_info`, and `netif_is_gtp()`.
- Dependencies/integration: depends on rtnetlink link-kind dispatch and standard netdevice/types headers.
- Risks/study notes: packed wire structs mirror spec layouts directly; optional flags (`GTP1_F_*`) are exposed but parsing/building logic is not in this header.
