# Research: sources/bpf-next/include/trace/events/sunrpc.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sunrpc.h`
- Purpose: very broad SunRPC client/server transport tracing: XDR buffers, client creation/lifetime, task states, replies/errors, socket/xprt state, rpcbind registration, svc request/xprt lifecycle, deferred requests, and RPC-over-TLS status.
- Important symbols/configuration: extensive use of event classes and local symbolic exports (`TRACE_DEFINE_ENUM`, `EM`/`EMe` tables, `show_*` helpers); address/endpoint helper macros (`SVC_RQST_ENDPOINT_*`, `SVC_XPRT_ENDPOINT_*`) standardize server/client socket capture; many events key off task IDs, client IDs, XIDs, and transport address strings.
- Dependencies/integration/risk/study notes: depends on a wide slice of SunRPC internals (`rpc_task`, `rpc_clnt`, `rpc_xprt`, `svc_rqst`, `sock_xprt`, XDR structs, misc macros from `trace/misc/sunrpc.h` and `net_probe_common.h`). This file is observability-critical but tightly coupled to internal struct layouts. Visible oddity: `TRACE_DEFINE_ENUM(RPC_XPRTSEC_TLS_ANON)` is not present although `rpc_show_xprtsec_policy()` prints it, so that enum export may rely on headers outside this snippet.
