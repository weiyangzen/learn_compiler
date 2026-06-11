# Research: sources/bpf-next/net/tipc/diag.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/diag.c`
- Purpose: registers TIPC with `SOCK_DIAG` so userspace can dump AF_TIPC socket state.
- Important symbols/config: `tipc_sock_diag_handler`, `tipc_diag_dump()`, `tipc_sock_diag_handler_dump()`, and cookie helper `__tipc_diag_gen_cookie()`.
- Dependencies/integration: uses generic netlink/sock_diag plumbing plus TIPC helpers `tipc_nl_sk_walk()`, `tipc_sk_fill_sock_diag()`, `tipc_dump_start()`, and `tipc_dump_done()`.
- Risks: only dump mode is supported; malformed request length returns `-EINVAL`, everything else falls back to `-EOPNOTSUPP`.
- Study notes: this file is small but important for observability; module init/exit only registers/unregisters the handler.
