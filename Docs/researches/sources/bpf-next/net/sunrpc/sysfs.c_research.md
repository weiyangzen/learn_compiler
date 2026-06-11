# Research: sources/bpf-next/net/sunrpc/sysfs.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/sysfs.c`
Purpose: creates SUNRPC sysfs topology for RPC clients, transport switches, and individual transports, and provides attributes for inspection and limited runtime mutation.

Important symbols/configuration:
- Top-level objects: `rpc_sunrpc_kset`, `rpc_sunrpc_client_kobj`, `rpc_sunrpc_xprt_switch_kobj`.
- Attribute groups:
- Client: `rpc_version`, `program`, `max_connect`.
- Transport: `dstaddr`, `srcaddr`, `xprtsec`, `xprt_info`, `xprt_state`, `del_xprt`.
- Transport switch: `xprt_switch_info`, `add_xprt`.
- Mutation handlers:
- `rpc_sysfs_xprt_dstaddr_store`: rewrites destination address string/address and forces disconnect.
- `rpc_sysfs_xprt_state_change`: toggles `offline`/`online`/`remove`.
- `rpc_sysfs_xprt_del_xprt`: unconditional offline+delete for non-main xprts.

Dependencies/integration role:
- Wraps `rpc_clnt`, `rpc_xprt`, and `rpc_xprt_switch` lifetimes in kobjects and namespace-aware sysfs types.
- Calls transport-layer helpers such as `xprt_force_disconnect`, `xprt_set_offline_locked`, `xprt_delete_locked`, `rpc_xprt_switch_add_xprt`, `xprt_create_transport`.
- Namespaces objects via `net_ns_type_operations`.

Risks:
- Sysfs store paths directly mutate live transport state and must take `XPRT_LOCKED`; wrong sequencing could race with normal xprt activity.
- `dstaddr_store` swaps RCU-protected address strings and reparses socket addresses; parse failure handling is thin after string replacement.
- Many show methods return `"<closed>"`/`"<not a socket>"`; callers must not assume stable object liveness.

Study notes:
- The file is both observability and admin surface; focus on store handlers for behavior changes.
- `rpc_sysfs_*_setup` / `*_destroy` map object lifetimes back to transport/client creation and teardown.
