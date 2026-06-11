# Research: sources/bpf-next/net/handshake/tlshd.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/tlshd.c`
- Purpose: TLS-specific handshake protocol adapter that packages kernel TLS handshake requests for a userspace `tlshd` handler and translates completion back to kernel consumers.
- Important symbols: `struct tls_handshake_req`, `tls_handshake_accept()`, `tls_handshake_done()`, `tls_handshake_proto`, exported entry points like `tls_client_hello_*()`, `tls_server_hello_*()`, `tls_handshake_cancel()`, `tls_handshake_close()`.
- Dependencies/integration: built on the generic handshake core plus kTLS, keyring APIs, and `uapi/linux/handshake.h` attribute IDs.
- Risks/study notes: completion passes `-status` to the consumer callback, so the netlink-reported status is interpreted as a positive errno-style code. PSK helpers populate peer identity arrays with explicit bounds. Session-close alert is only sent if `HANDSHAKE_F_REQ_SESSION` was set by successful completion.
