# Research: sources/bpf-next/net/sctp/endpointola.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/endpointola.c`
Purpose: implements the SCTP endpoint abstraction: initialization, lifetime, association list ownership, endpoint-level receive processing, and lookup helpers.

Important symbols/configuration:
- `sctp_endpoint_init()/new()/free()/destroy()` configure auth/addip/prsctp/reconf/ECN flags from per-net settings, initialize input queue and bind-address state, generate cookie auth key, create null shared key, and own the socket ref.
- `sctp_endpoint_add_asoc()` links non-temporary associations and updates TCP-style accept backlog accounting.
- `sctp_endpoint_bh_rcv()` is the endpoint-level work handler for chunks before an association exists or when association lookup must be retried.
- `sctp_endpoint_is_match()`, `sctp_endpoint_lookup_assoc()`, and `sctp_endpoint_is_peeled_off()` support endpoint/association demux.
- `gen_cookie_auth_key()` prepares the per-endpoint cookie HMAC key using SHA-256 precomputation.

Dependencies:
- SCTP auth, bind-address, endpoint hash/port allocation, input queue, socket callbacks, random/HMAC helpers, transport lookup.

Integration role:
- Endpoint is the socket-scoped anchor object below `struct sock` and above associations.
- This file wires SCTP-specific socket callbacks (`sk_data_ready`, `sk_write_space`) and base receive queue behavior.

Risks:
- Destruction is RCU-delayed and intertwined with socket and port-hash teardown.
- Endpoint receive path can create/find associations mid-stream, especially around AUTH and COOKIE-ECHO handling.
- Null shared-key setup is mandatory for AUTH-capable endpoints.

Study notes:
- Compare `sctp_endpoint_bh_rcv()` with `sctp_assoc_bh_rcv()` in `associola.c`; the former handles pre-association demux, the latter handles established association chunk processing.
