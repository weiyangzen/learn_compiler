# Research: sources/bpf-next/io_uring/cmd_net.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/cmd_net.c`
- Purpose: io_uring command dispatcher for socket-specific uring commands.
- Important symbols: support for `SIOCINQ`, `SIOCOUTQ`, `GETSOCKOPT`, `SETSOCKOPT`, TX timestamp multishot delivery, and `GETSOCKNAME` through `io_uring_cmd_sock()`.
- Dependencies/integration: operates on `struct socket` from `cmd->file->private_data`, uses socket-layer helpers (`do_sock_*`, `do_getsockname`, `skb_get_tx_timestamp`), and posts 32-byte CQEs for timestamp events.
- Risks/study notes: TX timestamp path requires `IO_URING_F_CQE32`, drains `sk_error_queue`, and encodes timestamp metadata into CQE flags plus a packed `io_timespec`.
