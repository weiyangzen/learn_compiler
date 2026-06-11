# Research: sources/bpf-next/net/core/sock_reuseport.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sock_reuseport.c`
- Purpose: manages `SO_REUSEPORT` socket groups, optional BPF selection/migration programs, and socket selection for incoming traffic or migrated children.
- Important symbols: group allocator `reuseport_alloc`, join/leave `reuseport_add_sock`, `reuseport_detach_sock`, `reuseport_stop_listen_sock`; selection `reuseport_select_sock`, `reuseport_migrate_sock`; program management `reuseport_attach_prog`, `reuseport_detach_prog`; CPU affinity tracking `reuseport_update_incoming_cpu`.
- Configuration/state: global `reuseport_lock`; ID allocation via `reuseport_ida`; `INIT_SOCKS` initial group capacity; group state keeps active sockets, closed sockets, attached BPF prog, `bind_inany`, `has_conns`, and `incoming_cpu`.
- Dependencies: IP/TCP socket states, BPF reuseport programs, RCU for group pointer publication, `bpf_sk_reuseport_detach`, and socket fields like `sk_incoming_cpu`, `sk_reuseport_cb`, `sk_hash`.
- Integration role: sits on the listener lookup path to choose a member socket after a port match, and supports TCP request migration when listeners are shutting down.
- Risks: correctness depends on carefully partitioning active vs closed sockets, resizing groups without breaking readers, and honoring migration capability rules; selection falls back to hash if BPF is absent or invalid, so bugs can silently shift load-balancing behavior.
- Study notes: understand the two selection modes separately: ordinary packet selection and migration of children from a closing listener. The “closed socket” partition is the unusual part.
