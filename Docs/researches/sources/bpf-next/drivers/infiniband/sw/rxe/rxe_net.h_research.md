# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.h`
- Purpose: Public declarations for RXE network bring-up/teardown and notifier registration.
- Important symbols: `rxe_net_add()`, `rxe_net_del()`, `rxe_register_notifier()`, `rxe_net_init()`, `rxe_net_exit()`.
- Dependencies/config: Pulls in socket and IPv6 network headers plus `linux/module.h`; this is a narrow interface header rather than a policy file.
- Integration role: Used by RXE device init/exit paths to create software RDMA devices over netdevices and manage global notifier state.
- Risks/study notes: Minimal surface; real semantics live in `rxe_net.c`.
