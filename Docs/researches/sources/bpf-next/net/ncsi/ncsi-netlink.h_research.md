# Research: sources/bpf-next/net/ncsi/ncsi-netlink.h

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-netlink.h`
- Purpose: private declarations for netlink response/timeout/error helpers used by other NCSI source files.
- Important symbols: `ncsi_send_netlink_rsp`, `ncsi_send_netlink_timeout`, `ncsi_send_netlink_err`.
- Dependencies/config: includes `internal.h` to share request/package/channel types and `linux/netdevice.h` for device references.
- Integration role: narrow interface from response/timeout paths back into the generic netlink transport layer.
- Risks: thin header only; correctness issues live in implementation, but this file makes cross-module coupling explicit.
- Study notes: read alongside `ncsi-rsp.c` and `ncsi-manage.c` timeout handling to understand when each notification is emitted.
