# Research: sources/bpf-next/net/packet/diag.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/packet/diag.c`
Purpose: exposes `AF_PACKET` socket state through `SOCK_DIAG` netlink dumps.

Important symbols/configuration:
- `pdiag_put_info()`, `pdiag_put_mclist()`, `pdiag_put_rings_cfg()`, `pdiag_put_fanout()` serialize packet-socket-specific attributes.
- `sk_diag_fill()` builds one `packet_diag_msg` plus optional nested attrs keyed by `req->pdiag_show`.
- `packet_diag_dump()` walks `net->packet.sklist` and emits multi-part dump responses.
- `packet_diag_handler` registers the AF_PACKET diag family handler.

Dependencies:
- Uses `struct packet_sock` internals from `internal.h`, plus generic sock-diag helpers (`sock_diag_put_meminfo`, `sock_diag_put_filterinfo`).

Integration role:
- Read-only introspection layer over the state maintained in `af_packet.c`.
- Honors capability checks for filter disclosure via `may_report_filterinfo`.

Risks:
- Dump paths must stay in sync with `packet_sock` layout and option semantics.
- `pdiag_put_mclist()` takes `rtnl_lock()` while walking the per-socket multicast list; ordering changes elsewhere could matter.

Study notes:
- Useful as a compact map of which `packet_sock` fields are externally observable and therefore ABI-relevant.
