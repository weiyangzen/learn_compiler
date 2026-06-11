# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mcast.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mcast.c`
- Purpose: RXE multicast-group membership management using `rxe_mcg` groups and per-QP `rxe_mca` attachments.
- Important symbols: `rxe_lookup_mcg()`, `rxe_attach_mcast()`, `rxe_detach_mcast()`, `rxe_get_mcg()`, and RB-tree helpers `__rxe_insert_mcg()/__rxe_remove_mcg()`.
- Dependencies: netdev multicast list ops (`dev_mc_add/del`), RB tree, kref, QP refs, and device multicast capability limits.
- Integration role: provides the multicast verbs attach/detach implementation and receive-side replication lookup structure.
- Risks: refcounting and lock discipline are central. There is speculative allocation plus lock-time recheck in both group and attachment creation. Capability counters enforce per-device and per-group limits.
- Study notes: the file comment is accurate and worth following; the two-layer `mcg`/`mca` model is the key concept.
