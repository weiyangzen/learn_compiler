# Research: sources/bpf-next/include/linux/sunrpc/svc.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svc.h`
Purpose: main SUNRPC server framework, covering services, thread pools, per-request state, program/version/procedure descriptors, request buffers, and XDR setup helpers. Important symbols/config: `struct svc_pool`, `struct svc_serv`, `struct svc_rqst`, `struct svc_program`, `struct svc_version`, `struct svc_procedure`, payload limits, and helpers like `svcxdr_init_decode()`, `svcxdr_init_encode()`, `svcxdr_set_auth_slack()`, `svcxdr_set_accept_stat()`. Dependencies/integration: integrates transport classes, auth, rpcbind registration, thread management, page/folio handling, and backchannel service. Risks/study notes: the request/reply page-array ownership contract is subtle and called out in comments; pool victim/stop handling is lockless-bit based; XDR head/page/tail layout and auth slack directly affect reply safety.
