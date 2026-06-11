# Research: sources/bpf-next/net/handshake/alert.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/alert.c`
- Purpose: helpers for sending and parsing TLS Alert records on kTLS sockets.
- Important symbols: `tls_alert_send()`, `tls_get_record_type()`, `tls_alert_recv()`.
- Dependencies/integration: uses `SOL_TLS` control messages, `TLS_SET_RECORD_TYPE` / `TLS_GET_RECORD_TYPE`, `sock_sendmsg()`, and tracepoints from `trace/events/handshake.h`.
- Risks/study notes: `tls_alert_recv()` assumes the caller has already ensured a 2-byte alert payload in the first kvec. `tls_alert_send()` treats any nonnegative `sock_sendmsg()` result as success, not verifying short sends.
