# Research: sources/bpf-next/net/llc/llc_if.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_if.c`
- Purpose: upper-layer API for LLC2 connection-oriented operations: data send, connect, disconnect.
- Important symbols: `llc_build_and_send_pkt()`, `llc_establish_connection()`, `llc_send_disc()`.
- Dependencies: builds synthetic connection events (`LLC_CONN_EV_TYPE_PRIM`) and hands them to `llc_conn_state_process()`; relies on `llc_lookup_established()` to avoid duplicate connects and on `llc_data_accept_state()`/`p_flag` gating.
- Integration role: this is the user-facing entrance into the connection state machine from socket operations or higher protocols.
- Risks/study notes: data sends are rejected while `p_flag` is set or when the state machine says data is not accepted, and the failure is latched in `failed_data_req`. `llc_establish_connection()` does not itself populate connection addresses; that must happen through state-machine actions or surrounding socket setup.
