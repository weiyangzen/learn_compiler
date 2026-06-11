# Research: sources/bpf-next/fs/smb/server/mgmt/user_session.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/user_session.c`
- Purpose: global SMB session lifecycle management, including session tables, channels, RPC handles, preauth sessions, tree-ID allocation, procfs introspection, and reconnect/expire flows.
- Important symbols: global `session_ida` and `sessions_table`; procfs helpers; RPC handle management (`ksmbd_session_rpc_open/close/method`); `ksmbd_session_destroy()`, lookup/register/deregister helpers; `ksmbd_user_session_get/put()`; preauth helpers; `destroy_previous_session()`; session creation via `ksmbd_smb2_session_create()`.
- Dependencies: ID allocation, user/tree/share management, IPC RPC calls, connection state helpers, file-table and durable-handle helpers, stats.
- Integration role: the authoritative owner of SMB session objects across connections, including multichannel binding support and session expiration/reconnect semantics.
- Risks: this file is highly concurrency-sensitive: sessions live in both a global hash and per-connection xarrays, plus per-session channel xarrays. Destroy/reconnect paths change connection states across all channels and wait for in-flight requests to drain. Reference counts start at 2 on creation, so ownership assumptions matter.
- Study notes: only SMB2-style sessions are created here. Binding-aware lookups allow a session to be found outside the current connection, but only if the channel is registered. `destroy_previous_session()` implements durable reconnect-style semantics by expiring a matching previous session only after all related connections quiesce.
