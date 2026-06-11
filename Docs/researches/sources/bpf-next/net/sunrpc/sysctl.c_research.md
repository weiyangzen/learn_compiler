# Research: sources/bpf-next/net/sunrpc/sysctl.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/sysctl.c`
Purpose: optional `CONFIG_SUNRPC_DEBUG` sysctl interface exposing SUNRPC debug flags and a read-only transport dump.

Important symbols/configuration:
- Exported globals: `rpc_debug`, `nfs_debug`, `nfsd_debug`, `nlm_debug`.
- `proc_dodebug`: custom parser/formatter for hex debug masks; writing `rpc_debug` also calls `rpc_show_tasks(&init_net)`.
- `proc_do_xprt`: returns `svc_print_xprts()` output through sysctl.
- `debug_table`, `rpc_register_sysctl`, `rpc_unregister_sysctl`: sysctl registration lifecycle under `/proc/sys/sunrpc`.

Dependencies/integration role:
- Depends on SUNRPC debug/task infrastructure and service transport reporting (`svc_print_xprts`).
- Only compiled when `CONFIG_SUNRPC_DEBUG` is enabled.

Risks:
- Hand-rolled parsing uses `simple_strtol` and whitespace checks; malformed user input returns `-EINVAL`.
- `transports` output is capped by a fixed 256-byte local buffer.

Study notes:
- This file is control-plane only; no transport logic here.
- `rpc_debug` write side effect is easy to miss and is likely intended for live debugging.
