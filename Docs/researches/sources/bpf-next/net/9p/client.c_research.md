# Research: sources/bpf-next/net/9p/client.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/client.c`
- Purpose: main 9P client session, request/fid management, RPC engine, and high-level protocol operations.
- Important symbols: protocol helpers `p9_is_proto_{dotl,dotu}()`, request alloc/lookup/refcounting (`p9_tag_alloc()`, `p9_tag_lookup()`, `p9_req_put()`), callback `p9_client_cb()`, RPC paths `p9_client_rpc()` / `p9_client_zc_rpc()`, client lifecycle `p9_client_create()/destroy()`, and the long list of operation wrappers (`attach`, `walk`, `open`, `read`, `write`, `stat`, `xattrwalk`, etc.).
- Dependencies: `net/9p` public headers, transport module callbacks, `protocol.h`, tracepoints, idr, kmem caches, netfs writeback structures.
- Integration role: owns per-client transport, negotiated `msize`/protocol version, request and fid ID spaces, sync/async response handling, zero-copy transport use when available, and marshals all core 9P messages.
- Risks: concurrency is dense. Request lifetime depends on carefully balanced refcounts across sender, receiver, and caller. Signal interruption interacts with flush/cancel semantics. RDMA and zero-copy paths have special cases around buffer allocation and iterator rollback. `p9_tag_cleanup()` logs leftover requests but only decrements refs, so leaks can persist if external refs survive.
- Study notes: `p9_client_prepare_req()` auto-sizes request/response buffers using `p9_msg_buf_size()`. Version negotiation can downgrade `proto_version` and shrink `msize`. `BeginDisconnect` permits only `TCLUNK`.
