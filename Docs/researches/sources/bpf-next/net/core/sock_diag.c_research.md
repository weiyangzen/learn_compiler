# Research: sources/bpf-next/net/core/sock_diag.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sock_diag.c`
- Purpose: generic socket-diagnostics netlink core for handler registration, cookie generation, filter/memory reporting, destroy commands, and async destroy-event broadcast.
- Important symbols: `__sock_gen_cookie`, `sock_diag_check_cookie`, `sock_diag_save_cookie`, `sock_diag_put_meminfo`, `sock_diag_put_filterinfo`, handler registry `sock_diag_register`/`sock_diag_unregister`, command dispatch `__sock_diag_cmd`, destroy path `sock_diag_destroy`, deferred notifier `sock_diag_broadcast_destroy`.
- Configuration/state: per-family handler table `sock_diag_handlers[AF_MAX]`, optional inet compatibility hook `inet_rcv_compat`, per-net `diag_nlsk`, global `broadcast_wq`; initialized via `device_initcall(sock_diag_init)`.
- Dependencies: netlink, module refcounting, `sock_load_diag_module()`, family-specific `sock_diag_handler` implementations, per-net registration, generic socket cookie/meminfo helpers from `sock.c`.
- Integration role: bridges socket internals to userspace diagnostic tooling; also coordinates destroy-event fanout for listeners interested in socket teardown.
- Risks: async destroy broadcasting deliberately delays final `sk_destruct`; correctness depends on handler module lifetime, RCU visibility, and successful workqueue/netlink allocation.
- Study notes: separate the two user-visible planes: request/response netlink commands and out-of-band destroy multicasts.
