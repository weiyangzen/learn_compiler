# Research: sources/bpf-next/net/handshake/request.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/request.c`
- Purpose: owns handshake request allocation, socket-to-request hashing, submission, completion, cancelation, and destruction.
- Important symbols: global `handshake_rhashtbl`, `handshake_req_alloc()`, `handshake_req_submit()`, `handshake_complete()`, `handshake_req_cancel()`, `handshake_sk_destruct()`.
- Dependencies/integration: uses `rhashtable`, per-net state from `handshake_pernet()`, netlink notifications via `handshake_genl_notify()`, and socket destructor interposition to clean up outstanding requests when sockets die.
- Risks/study notes: request lifetime is delicate. Submit replaces `sk_destruct`, inserts into the hash, enqueues pending work, then notifies userspace. Completion and cancel both use `HANDSHAKE_F_REQ_COMPLETED` to resolve races. Destroy removes the request from the hash table and frees it, with optional protocol `hp_destroy()` callback first.
