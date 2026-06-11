# Research: sources/bpf-next/net/xdp/xsk_diag.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xsk_diag.c`
- Purpose: sock_diag exporter for AF_XDP sockets.
- Important symbols/config: `xsk_diag_fill()` emits info, ring config, UMEM info, meminfo, and stats based on `xdiag_show`; `xsk_diag_dump()` iterates `net->xdp.list`; registered via `sock_diag_register()`.
- Dependencies/integration: reads socket/pool/queue state under `xs->mutex` and the per-net XDP socket registry from `xsk.c`.
- Risks/study notes: skips sockets in `XSK_UNBOUND` state; payload sizing failures cancel the whole netlink message.
