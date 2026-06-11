# Research: sources/bpf-next/include/linux/sunrpc/bc_xprt.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/bc_xprt.h`
Purpose: API surface for SUNRPC backchannel request allocation and transport support, primarily for NFSv4.1 callbacks. Important symbols/config: `xprt_lookup_bc_request()`, `xprt_setup_backchannel()`, `xprt_destroy_backchannel()`, `xprt_setup_bc()`, `xprt_bc_max_slots()`, and `svc_is_backchannel()`, all gated by `CONFIG_SUNRPC_BACKCHANNEL`. Dependencies/integration: spans client transport (`rpc_xprt`), service transport (`svc_serv`/`svc_rqst`), and task/request infrastructure. Risks/study notes: non-backchannel builds compile to stubs/no-ops, so callers must tolerate absent functionality; shared backchannel lifetime spans both client and server objects.
