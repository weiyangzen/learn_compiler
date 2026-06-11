# Research: sources/bpf-next/net/sctp/associola.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/associola.c`
Purpose: implements the SCTP association object lifecycle and much of its per-association state management: initialization, transport membership, timers, PMTU, rwnd, migration, and ASCONF bookkeeping.

Important symbols/configuration:
- `sctp_association_init()/new()/free()/destroy()` manage creation, reference counts, timers, queues, stream setup, AUTH material, and teardown.
- `sctp_assoc_add_peer()/rm_peer()/lookup_paddr()` manage per-association transports and update primary/active/retransmission path pointers.
- `sctp_assoc_control_transport()`, `sctp_select_active_and_retran_path()`, and `sctp_assoc_update_retran_path()` implement path state transitions and path selection policy.
- `sctp_assoc_bh_rcv()` is the association-level input workqueue handler feeding chunks through `sctp_do_sm()`.
- `sctp_assoc_rwnd_increase()/decrease()` manage advertised receive window and window-update SACK generation.
- `sctp_assoc_set_bind_addr_from_ep()/..._from_cookie()` populate local bind addresses from endpoint or COOKIE data.

Dependencies:
- Central SCTP headers and state machine, endpoint/transport/chunk/stream/auth/outqueue/inqueue/ulpqueue/TSN map helpers, timers, IDR, socket state.

Integration role:
- This is the core ownership node between endpoint and transports; other SCTP modules hang off the association object extensively.
- Many socket options are copied from `struct sctp_sock` into association defaults here.

Risks:
- Extensive lifetime coupling: endpoint refs, socket refs, timers, RCU transport list removal, and per-chunk transport pointers.
- Path-selection behavior mixes RFC requirements with Linux-specific heuristics (`score`, error count, `last_time_heard`).
- Association update/restart logic mutates state deeply; partial failure here can leave mixed old/new transport state.

Study notes:
- Read lifecycle first, then peer-path management, then receive-window logic.
- Track these pointer roles carefully: `primary_path`, `active_path`, `retran_path`, `last_data_from`.
