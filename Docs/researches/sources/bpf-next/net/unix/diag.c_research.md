# Research: sources/bpf-next/net/unix/diag.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/diag.c`
- Purpose: SOCK_DIAG handler for AF_UNIX sockets.
- Important symbols/config: dump helpers for name/VFS/peer/icons/rqlen/uid; `unix_diag_dump()` for table walks; `unix_diag_get_exact()` for inode-based lookup; registered as `sock_diag_handler` for `AF_UNIX`.
- Dependencies: AF_UNIX hash tables and helper APIs (`unix_inq_len`, `unix_outq_len`, `unix_peer_get`), netlink/SOCK_DIAG infrastructure, and user namespace UID munging.
- Integration role: user-visible monitoring/control-plane endpoint used by diagnostic tools.
- Risks: iterates socket tables under bucket locks and may retry message sizing for exact lookups. Field visibility depends on `udiag_show` bits and current socket state.
- Study notes: pairs naturally with `/proc/net/unix` support in `af_unix.c`; this file is the structured netlink version.
