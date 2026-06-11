# Research: sources/bpf-next/net/rds/recv.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/recv.c`
- Purpose: generic receive-side delivery from transport-provided `rds_incoming` objects to bound sockets, plus ping/pong handshake handling, congestion accounting, control-message export, and recv queue draining.
- Important symbols: `rds_recv_incoming` validates sequence progression, handles ping/probe control packets, processes extension headers via `rds_recv_incoming_exthdrs`, and enqueues to `rs_recv_queue`; `rds_recvmsg` serves data, notifications, congestion cmsgs, timestamps, and zerocopy completions; `rds_recv_hs_exthdrs` updates multipath/peer-generation state.
- Dependencies/integration/risks: central bridge between transports (`loop`, IB, TCP via callbacks) and socket-visible behavior; uses `rds_find_bound`, congestion map helpers, and `message.c` extension parsing; risks are receive-queue races with socket teardown, frag retransmit handling via `RDS_FLAG_RETRANSMITTED`, and handshake state changes affecting multipath fan-out.
