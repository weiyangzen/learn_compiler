# Research: sources/bpf-next/fs/afs/cell.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/cell.c`
Purpose: cell record allocation, lookup, activation, DNS/VL server refresh, lifecycle management, GC, and root-cell installation. Key symbols: `afs_alloc_cell()`, `afs_lookup_cell()`, `afs_cell_init()`, `afs_update_cell()`, `afs_use/get/put/unuse_cell()`, `afs_manage_cell()`, `afs_cell_purge()`.
Dependencies: DNS resolver, VL server list/address parsing, RB trees, workqueues/timers, proc setup, and a large set of cell/server/volume helpers from `internal.h`. Integration role: foundational namespace/endpoint management for the whole AFS client.
Risks: state machine (`SETTING_UP`, `UNLOOKED`, `ACTIVE`, `REMOVING`, `DEAD`) and active/ref counts are complex; cell destruction is asynchronous and tied to timers/workqueues. Study notes: cell names are normalized to lowercase and prefixed internally with `.`; DNS-derived TTL is clamped between tunable min/max bounds.
