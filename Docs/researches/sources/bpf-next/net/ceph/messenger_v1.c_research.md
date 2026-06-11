# Research: sources/bpf-next/net/ceph/messenger_v1.c

Source group: `group-004044-f94745c09129`
Grouped report: `Docs/researches/groups/group-004044-f94745c09129_research.md`

## `sources/bpf-next/net/ceph/messenger_v1.c`
- Purpose: msgr1 protocol engine layered on the common messenger core, handling banner/connect handshake, tag-based framing, CRC/footer validation, and incremental socket reads/writes.
- Important symbols: TCP helpers (`ceph_tcp_recvmsg/page`, `ceph_tcp_sendmsg/page`), kvec output staging (`con_out_kvec_*`), handshake preparation (`prepare_write_banner/connect/seq`, `prepare_read_banner/connect/tag`), message transfer (`prepare_write_message()`, `read_partial_message()`), and protocol entry points `ceph_con_v1_try_read/write()`, `ceph_con_v1_revoke()`, `ceph_con_v1_reset_*()`.
- Configuration/dependencies: depends on Ceph auth callbacks via `con->ops`, CRC32C, messenger feature bits such as `CEPH_FEATURE_MSG_AUTH` and `CEPH_FEATURE_MSGR_KEEPALIVE2`, and common message cursor helpers for payload pages.
- Integration role: implements the client side of msgr1 session establishment and steady-state traffic. It maps messenger core states into msgr1 sub-states (`V1_BANNER`, `V1_CONNECT_MSG`, `OPEN`) and feeds completed messages back through `ceph_con_process_message()`.
- Risks: many paths rely on partially-filled buffers and negative `in_base_pos` for skip/discard semantics; revoke logic mutates outstanding wire layout mid-send; protocol handling mixes auth retries, feature negotiation, and session-reset recovery, so regressions can be cross-cutting.
- Study notes: the cleanest read order is `ceph_con_v1_try_write()` for outbound handshake/message flow, `ceph_con_v1_try_read()` for inbound dispatch, then `process_connect()` for the session-state machine and compatibility cases.
