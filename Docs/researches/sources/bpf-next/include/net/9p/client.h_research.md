# Research: sources/bpf-next/include/net/9p/client.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/9p/client.h`
- Purpose: client-side state and API for issuing 9P requests over an abstract transport.
- Important symbols: protocol/version enums, transport/request status enums, `struct p9_req_t`, `struct p9_client`, parsed mount option structs (`p9_client_opts`, `p9_fd_opts`, `p9_rdma_opts`, `p9_session_opts`, `v9fs_context`), `struct p9_fid`, `struct p9_dirent`, and the large set of `p9_client_*` RPC wrappers.
- Dependencies: IDR, tracepoints, utsname, netfs/io iterators, and transport module abstraction from `transport.h`.
- Integration role: this is the active client library used by v9fs. It owns fid/request tracking, negotiated `msize`, transport binding, parsed mount/session options, and higher-level RPC helpers for filesystem operations.
- Risks: reference-counting is central. `p9_req_get/put` and `p9_fid_get/put` are not optional, and the last `p9_fid_put()` triggers a clunk RPC. Transport disconnect state (`Connected`/`BeginDisconnect`/`Disconnected`/`Hung`) also affects semantics.
- Study notes: distinguish three layers here: mount-option parsing (`v9fs_context`), connection/request management (`p9_client`, `p9_req_t`), and per-handle filesystem objects (`p9_fid`).
