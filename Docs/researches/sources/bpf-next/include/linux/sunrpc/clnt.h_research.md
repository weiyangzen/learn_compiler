# Research: sources/bpf-next/include/linux/sunrpc/clnt.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/clnt.h`
Purpose: high-level RPC client object model and public client API for creation, calls, transport switching, metrics, and rpcbind interaction. Important symbols/config: `struct rpc_clnt`, `struct rpc_program`, `struct rpc_version`, `struct rpc_procinfo`, `struct rpc_create_args`, `RPC_CLNT_CREATE_*` flags, and call helpers such as `rpc_call_async()`/`rpc_call_sync()`. Dependencies/integration: ties together transport (`xprt.h`), authentication, scheduler, timers, XDR, pipefs, sysfs/debugfs, and multipath transport switching. Risks/study notes: many creation flags alter retry/disconnect/error semantics; client cloning and transport switching imply shared state/lifetimes; backchannel and multipath fields make this a central integration hub.
