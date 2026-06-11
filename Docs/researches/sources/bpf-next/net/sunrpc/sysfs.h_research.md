# Research: sources/bpf-next/net/sunrpc/sysfs.h

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/sysfs.h`
Purpose: minimal declarations for the SUNRPC sysfs wrapper objects and public setup/teardown helpers.

Important symbols/configuration:
- `struct rpc_sysfs_xprt_switch`: embeds `kobject`, owning `net`, `rpc_xprt_switch`, and a representative `rpc_xprt`.
- `struct rpc_sysfs_xprt`: embeds `kobject`, backing `rpc_xprt`, and parent `rpc_xprt_switch`.
- Public APIs: `rpc_sysfs_init/exit`, client/xprt-switch/xprt setup and destroy helpers.

Dependencies/integration role:
- Shared header between core transport code and sysfs implementation.
- Binds sysfs object types to `rpc_xprt_switch` and `rpc_xprt` lifecycle.

Risks:
- Header exposes only part of the object model; client wrapper struct is intentionally opaque here.
- Signature `rpc_sysfs_xprt_switch_destroy(struct rpc_xprt *xprt)` is notable because implementation takes `struct rpc_xprt_switch *`; worth checking for prototype drift in surrounding tree.

Study notes:
- Best read together with `sysfs.c`; by itself it mostly establishes ownership boundaries and public hooks.
