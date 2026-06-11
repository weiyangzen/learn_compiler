# Research: sources/bpf-next/fs/afs/main.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/main.c`
- Purpose: module entry/exit and per-network-namespace bootstrap for the AFS client.
- Important symbols/configuration: module params `debug` and `rootcell`; global workqueues `afs_wq`, `afs_async_calls`, `afs_lock_manager`; architecture-specific `afs_init_sysname`; `afs_net_init()`/`afs_net_exit()` and `late_initcall(afs_init)`.
- Dependencies: `internal.h` plus procfs, random UUID generation, pernet registration, socket init, cell DB init, and filesystem registration.
- Integration role: creates namespace-local `struct afs_net`, seeds sysname substitution, brings up `/proc`, cell state, RxRPC socket transport, and globally registers the `afs` filesystem.
- Risks: init/unwind order is delicate; namespace teardown must stop probing, purge cells, wait for server destruction, close sockets, and only then free RCU data like `address_prefs`.
- Study notes: read together with `super.c` and `rxrpc.c`; this file shows subsystem construction order and what global resources exist before mounts begin.
