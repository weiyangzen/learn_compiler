# Research: sources/bpf-next/net/ceph/messenger_v2.c

Source group: `group-004044-f94745c09129`
Grouped report: `Docs/researches/groups/group-004044-f94745c09129_research.md`

## `sources/bpf-next/net/ceph/messenger_v2.c`
- Purpose: msgr2 protocol engine with frame descriptors, separate control/data segments, reconnect cookies/sequences, HMAC authentication, and optional AES-GCM secure mode.
- Important symbols: frame/preamble helpers (`init_frame_desc()`, `encode/decode_preamble()`, `decode_epilogue()`), crypto setup (`setup_crypto()`, `con_hmac_sha256()`, `gcm_crypt()`), control-frame preparation/processing (`prepare_*`, `process_*` for hello/auth/ident/session/ack), data/tail handling (`prepare_message_plain/secure()`, `decrypt_tail()`), and protocol entry points `ceph_con_v2_try_read/write()`, `ceph_con_v2_revoke*()`, `ceph_con_v2_reset_*()`.
- Configuration/dependencies: uses kernel AEAD crypto (`gcm(aes)`), SHA-256/HMAC, scatterlists, iov_iter, TCP corking, page vectors, Ceph auth callbacks, and shared message cursor helpers. Secure/plain behavior pivots on `con->v2.con_mode`.
- Integration role: this is the modern transport for Ceph clients. It performs feature/banner negotiation, auth method negotiation, session connect vs reconnect using cookies/global/connect seqs, then frame-based message exchange with optional encrypted tails and integrated ack/keepalive control frames.
- Risks: state space is large: transport state, in/out sub-states, secure/plain branches, sparse-read handling, and revoke paths all interact. Secure mode allocates whole encrypted tails and SG tables, so memory pressure and cleanup paths matter. Nonce/HMAC/GCM reset correctness is security-critical.
- Study notes: anchor on `ceph_con_v2_try_write()` and `ceph_con_v2_try_read()`, then map helper families by phase: banner/auth/session establishment, control-frame processing, plain-message path, secure-message path. `process_server_ident()` and `process_session_reconnect_ok()` are key session handoff points.
