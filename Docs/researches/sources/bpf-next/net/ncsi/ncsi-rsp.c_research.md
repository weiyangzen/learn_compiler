# Research: sources/bpf-next/net/ncsi/ncsi-rsp.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-rsp.c`
- Purpose: validate received NCSI responses, dispatch them by packet type, update cached device/package/channel state, and bridge netlink-originated requests back to userspace.
- Important symbols: validator `ncsi_validate_rsp_pkt`; BCD helper `decode_bcd_u8`; many per-response handlers (`ncsi_rsp_handler_*`), especially capability/version/state/statistics/OEM/GMCMA handlers; dispatch table `ncsi_rsp_handlers`; receive entrypoint `ncsi_rcv_rsp`.
- Dependencies/config: depends on `ncsi-pkt.h`, command/request state from `internal.h`, netlink helper hooks, and AEN delegation for `NCSI_PKT_AEN`.
- Integration role: this is the receive-side counterpart to `ncsi-cmd.c`; it completes request lifecycles, feeds data back into the management state machine, and triggers netlink replies for user-driven commands.
- Risks: variable-length handlers (`GP`, `OEM`, `PLDM`, `GMCMA`) rely on payload lengths validated elsewhere; several handlers allocate/replace filter tables without visible cleanup of previously allocated buffers in the same path, so repeated probing/reset patterns deserve scrutiny. Dispatch also assumes request ID uniqueness until timeout/free.
- Study notes: the file’s logic splits cleanly into “validate common framing”, “update internal caches/modes/stats”, and “free request / notify netlink”; response handlers are mostly state mutation with minimal control flow.
