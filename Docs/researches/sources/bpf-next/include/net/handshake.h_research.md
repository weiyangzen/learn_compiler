# Research: sources/bpf-next/include/net/handshake.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/handshake.h`
- Purpose: generic netlink-backed TLS handshake service API for kernel consumers.
- Important symbols: `struct tls_handshake_args`, completion callback `tls_done_func_t`, client/server hello entry points for anonymous/x509/PSK modes, and cancel/close helpers.
- Dependencies/integration: depends on `struct socket`/`struct sock`, keyrings/certs via `key_serial_t`, and ancillary-message helpers for TLS alerts/record types.
- Risks/study notes: API is asynchronous via `ta_done`; fixed-size `ta_my_peerids[5]` is a visible capacity constraint.
