# Research: sources/bpf-next/fs/afs/server.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/server.c`
- Purpose: lifecycle management for fileserver records keyed by UUID.
- Important symbols/configuration: lookup/create path `afs_lookup_server()`, address refresh `afs_check_server_record()`, GC timer/destroyer, `afs_find_server()` by `rxrpc_peer`, server active/reference accounting, and callback give-up on destruction.
- Dependencies: cell RB tree, VL address lookup, fileserver probing, peer appdata binding, workqueues/timers/RCU, and server state flags like `UNCREATED`, `CREATING`, `NEEDS_UPDATE`, `EXPIRED`.
- Integration role: maintains canonical server objects shared across volumes and operations, including their endpoint-state snapshots and procfs presence.
- Risks: creation is multi-phase and waitable; failed creation toggles `UNCREATED`/`CREATING` and records `create_error`; expiry logic depends on `active`, net/cell liveness, and flags; destroyer unbinds peer metadata and may send callback relinquish RPCs.
- Study notes: distinguish `ref` from `active`; many callers hold both semantics indirectly, which explains timer suppression and GC behavior.
