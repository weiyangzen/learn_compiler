# Research: sources/bpf-next/fs/lockd/lockd.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/lockd.h`
- Purpose: main internal header for lockd, defining shared structs, constants, protocol metadata, and cross-file prototypes.
- Important symbols: debug flags; wire-status aliases like `nlm4_deadlock`; `struct nlm_host`, `struct nsm_handle`, `struct nlm_lockowner`, `struct nlm_wait`, `struct nlm_rqst`, `struct nlm_file`, `struct nlm_block`; helper accessors `nlm_addr()`, `nlm_srcaddr()`; request validation `nlm_privileged_requester()`; lock comparison and `lockd_set_file_lock_range4()`.
- Dependencies/configuration: references `CONFIG_LOCKD_V4`, IPv6 helpers, SunRPC, exportfs, and lockd netns state; exposes interfaces implemented across `host.c`, `clntproc.c`, `clntlock.c`, `mon.c`, and server-side files not included here.
- Integration role: this header is the subsystem’s shared ABI within the kernel source tree; all provided lockd `.c` files depend on its type layout and prototypes.
- Risks: structure fields are concurrency-heavy and many are manipulated under different locks depending on client/server role; several prototypes refer to files not present here, so only local call contracts are visible.
- Study notes: use this as the map before reading the implementation files; `struct nlm_host` is especially central.
