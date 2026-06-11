# Research: sources/bpf-next/include/linux/sunrpc/xprtmultipath.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xprtmultipath.h`
Purpose: client-side transport-switch and multipath iteration API. Important symbols/config: `struct rpc_xprt_switch`, `struct rpc_xprt_iter`, `struct rpc_xprt_iter_ops`, and APIs to allocate/get/put switches, add/remove transports, initialize iterators, and query addresses. Dependencies/integration: used by `rpc_clnt` to manage multiple transports and failover/load-balancing policy. Risks/study notes: lifetime is split across spinlocks, krefs, and RCU; iterator mode (all/offline/round-robin) influences transport selection semantics.
