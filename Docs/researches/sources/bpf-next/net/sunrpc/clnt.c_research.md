# Research: sources/bpf-next/net/sunrpc/clnt.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/clnt.c`
- Purpose: core high-level RPC client engine and finite-state-machine for requests.
- Important symbols: client creation/cloning (`rpc_create`, `rpc_clone_client`, `rpc_switch_client_transport`), task runners (`rpc_run_task`, `rpc_call_sync`, `rpc_call_async`), FSM states (`call_start` through `call_decode`), transport iteration helpers, and reply-page preparation.
- Dependencies: transports, auth framework, pipefs/sysfs/debugfs integration, networking helpers, tracepoints, backchannel support, and RPC scheduling/task infrastructure.
- Integration role: this is the central client orchestration layer. It creates clients/transports, manages per-client transport sets, binds/authenticates/transmits RPCs, handles retries/timeouts, decodes replies, and integrates optional features like backchannel and transport trunking.
- Risks: state machine complexity is high, especially around retransmit, credential refresh, verifier failure, and transport replacement; reference management spans `rpc_clnt`, `rpc_xprt`, tasks, and auth objects; many paths intentionally retry after protocol/auth errors.
- Study notes: the numbered `call_*` functions are the core execution model. Following `rpc_run_task -> call_start -> ... -> call_decode` gives the clearest overview.
