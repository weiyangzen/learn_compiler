# Research: sources/bpf-next/fs/afs/server_list.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/server_list.c`
- Purpose: builds and manages per-volume lists of fileservers derived from VLDB entries.
- Important symbols/configuration: `afs_alloc_server_list()`, `afs_put_serverlist()`, `afs_annotate_server_list()`, attach/reattach/detach helpers; replication mode `ro_replicating`.
- Dependencies: VLDB entry layout, server lookup/creation, cell volume-server linkage via `server->volumes`, and server-entry exclusion flags.
- Integration role: converts VLDB placement data into an ordered, reference-held server list attached to a volume and used later by rotation.
- Risks: RO release handling is policy-heavy: `NEWREPSITE` and `DONTUSE` influence exclusion and cutover; insertion-sort also deduplicates UUID matches; if all candidates disappear, the file returns `-EDESTADDRREQ`.
- Study notes: pair this with `validation.c` and `rotate.c`; replication mode affects how callback/volsync changes are interpreted.
