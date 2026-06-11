# Research: sources/bpf-next/net/phonet/pep.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/pep.c`
Purpose: full Phonet pipe endpoint protocol (`PN_PROTO_PIPE`) with connection setup, control messaging, flow control, queued data/control receive paths, optional GPRS attachment, and socket ops.

Important symbols/configuration:
- `pep_alloc_skb()`, `pep_reply()`, `pep_indicate()`, `pipe_handler_request()` build PEP protocol messages.
- Connection/control state is encoded on `sk_state` with TCP state constants; comments document the mapping.
- `pipe_do_rcv()` handles established/passive endpoint traffic; `pipe_handler_do_rcv()` handles active connector responses/data.
- `pep_sock_accept()`, `pep_sock_connect()`, `pep_sock_enable()` implement connection establishment.
- Flow control uses `tx_fc`, `rx_fc`, `tx_credits`, `rx_credits`, with helpers `pipe_grant_credits()`, `pipe_rcv_status()`, `pipe_start_flow_control()`.
- `pep_setsockopt()` / `pep_getsockopt()` expose PEP handle, init state, and GPRS encapsulation (`PNPIPE_ENCAP`).
- `pep_sendmsg()` / `pep_recvmsg()` enforce message boundaries and PEP-specific blocking/credit semantics.

Dependencies:
- Uses Phonet core send helper `pn_skb_send()`, generic socket lookup/hash helpers from `socket.c`, and GPRS bridge support in `pep-gprs.c`.

Integration role:
- Provides the `SOCK_SEQPACKET` Phonet transport; registered as `PN_PROTO_PIPE`.
- Bridges between userspace sockets and Phonet control/data frames, and optionally to a netdevice.

Risks:
- State machine is nontrivial and overloaded onto TCP constants; transitions are easy to misread.
- Credit-based flow control influences blocking send semantics and callback wakeups.
- Accept path creates child sockets manually and links them into listener-owned hash lists; lifetime/unhash interactions are subtle.

Study notes:
- Read the top comment mapping `sk_state` first.
- Separate “active connector” vs “listening/accepted endpoint” paths; the file mixes both.
- The ctrlreq queue and `MSG_OOB` handling are special-case behavior worth tracing carefully.
