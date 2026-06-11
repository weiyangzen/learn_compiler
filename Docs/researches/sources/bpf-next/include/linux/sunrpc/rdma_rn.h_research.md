# Research: sources/bpf-next/include/linux/sunrpc/rdma_rn.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/rdma_rn.h`
Purpose: small notification API for RPC/RDMA to be told when an RDMA device is going away. Important symbols/config: `struct rpcrdma_notification`, `rpcrdma_rn_register()`, `rpcrdma_rn_unregister()`, and IB client registration helpers. Dependencies/integration: depends on `rdma/ib_verbs.h` and is consumed by RPC/RDMA transport code. Risks/study notes: callback ordering versus device teardown is the main concern; the struct is intentionally minimal and index-based.
