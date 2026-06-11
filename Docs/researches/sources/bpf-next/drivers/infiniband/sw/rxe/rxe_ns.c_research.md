# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.c`
- Purpose: Stores RXE receive sockets per network namespace and hooks them into kernel per-netns registration.
- Important symbols: `struct rxe_ns_sock` holds `rxe_sk4`/`rxe_sk6`; `rxe_ns_exit()` releases tunnel sockets during netns teardown; `rxe_ns_pernet_sk{4,6}()` and setters expose RCU-managed accessors; `rxe_namespace_init()/exit()` register/unregister `pernet_operations`.
- Dependencies/config: Uses `net_generic()`, `register_pernet_subsys()`, RCU primitives, and UDP tunnel teardown. IPv6 pieces are conditional on `CONFIG_IPV6`.
- Integration role: `rxe_net.c` reuses these per-netns sockets instead of creating one socket per device.
- Risks/study notes: Setters call `synchronize_rcu()`, so they are correctness-focused but potentially blocking. Teardown assumes `sk->sk_socket` remains valid at namespace exit.
