# Research: sources/bpf-next/fs/ocfs2/reservations.h

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/reservations.h`
- Purpose: Defines the reservation data structures and public APIs used by OCFS2 allocation code.
- Important symbols: `struct ocfs2_alloc_reservation` stores current window, last allocation history, LRU linkage, and type flags; `struct ocfs2_reservation_map` owns the rb-tree, backing bitmap pointer, and LRU list; flags `OCFS2_RESV_FLAG_TMP` and `OCFS2_RESV_FLAG_DIR` affect window behavior.
- Dependencies/configuration: Exposes `OCFS2_DEFAULT_RESV_LEVEL`, `OCFS2_MAX_RESV_LEVEL`, and `OCFS2_MIN_RESV_LEVEL` as tuning bounds assumed by `reservations.c`.
- Integration role: Thin ABI between allocator users and the reservation engine.
- Risks: Comments imply semantic requirements that callers must follow, especially around restart/uninit and reporting consumed bits.
- Study notes: Read alongside `reservations.c`; on its own, this file mostly defines state layout and API expectations.
