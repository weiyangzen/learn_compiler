# Research: sources/bpf-next/net/bluetooth/bnep/sock.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/sock.c`
- Purpose: Control socket family for BNEP management ioctls.
- Important symbols: `bnep_sock_create`, `do_bnep_sock_ioctl`, compat handler, `bnep_sock_init/cleanup`.
- Dependencies: AF_BLUETOOTH core helpers from `af_bluetooth.c`, BNEP core APIs, procfs support.
- Integration role: Registers `BTPROTO_BNEP`, creates raw control sockets, and translates ioctls into session management operations like add/delete/list/info.
- Risks: `BNEPCONNADD` transfers ownership expectations around the looked-up connected socket; on success the reference is intentionally not dropped here because the session keeps it. Compat ioctl has a custom path only for `BNEPGETCONNLIST`.
- Study notes: This is not the packet data plane; it is an admin/control endpoint for user space PAN managers.
