# Research: sources/bpf-next/net/sunrpc/xprtrdma/Makefile

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/Makefile`
Purpose: Kbuild composition for the `rpcrdma` module.

Important symbols/configuration:
- Built when `CONFIG_SUNRPC_XPRT_RDMA=y/m`: `obj-$(CONFIG_SUNRPC_XPRT_RDMA) += rpcrdma.o`.
- Core object list in `rpcrdma-y`: client transport, verbs/MR ops, server-side RDMA pieces, module init.
- `backchannel.o` included only under `CONFIG_SUNRPC_BACKCHANNEL`.

Dependencies/integration role:
- Declares that client and server RPC-over-RDMA code ship in one module.
- Feature split shows backchannel support is optional at build time.

Risks:
- Object order is mostly link order, but composition hints at tight coupling between client/server RDMA code in one binary.

Study notes:
- Useful as an index for RDMA subsystem surface area in this subset.
