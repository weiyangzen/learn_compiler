# Research: sources/bpf-next/net/sunrpc/xprtrdma/module.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/module.c`
Purpose: `rpcrdma` module init/exit glue, sequencing IB client registration with server and client RDMA transport initialization.

Important symbols/configuration:
- Module metadata: aliases `svcrdma`, `xprtrdma`, `rpcrdma6`.
- `rpc_rdma_init`: registers IB client, then `svc_rdma_init`, then `xprt_rdma_init`, with staged unwinding on failure.
- `rpc_rdma_cleanup`: reverse-order teardown via `xprt_rdma_cleanup`, `svc_rdma_cleanup`, `rpcrdma_ib_client_unregister`.

Dependencies/integration role:
- Integration point joining client RPC/RDMA and server svc_rdma subsystems into a single loadable module.

Risks:
- Ordering is deliberate: IB client must exist before subsystems needing device callbacks; cleanup reverses that.
- Minimal code, but failures here decide whether partial init is safely unwound.

Study notes:
- Read this last; it mainly confirms subsystem startup order and module aliases.
