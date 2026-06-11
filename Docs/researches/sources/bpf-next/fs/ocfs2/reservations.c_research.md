# Research: sources/bpf-next/fs/ocfs2/reservations.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/reservations.c`
- Purpose: Implements allocation reservations over a bitmap-backed cluster allocator, using an rb-tree of reserved windows plus an LRU list for reuse/cannibalization.
- Important symbols: Global `resv_lock` serializes reservation-map mutations; `ocfs2_resv_window_bits()` derives window size from `osb_resv_level` and directory-vs-file policy; `ocfs2_resv_insert()`, `ocfs2_find_resv_lhs()`, and `__ocfs2_resv_find_window()` manage placement in the reservation rb-tree; `ocfs2_resmap_find_free_bits()` scans the underlying disk bitmap for the best free run inside a gap; `ocfs2_cannibalize_resv()` steals space from the oldest reservation when no gap is available; `ocfs2_resmap_resv_bits()` and `ocfs2_resmap_claimed_bits()` are the external acquire/consume interface.
- Dependencies/configuration: Uses `osb->osb_resv_level` and `osb->osb_dir_resv_level`; debug builds enable `OCFS2_CHECK_RESERVATIONS`, which validates ordering, overlap, and bitmap consistency.
- Integration role: Provides locality and fragmentation reduction for cluster allocation by keeping per-inode windows instead of repeated global free-space scans.
- Risks: Correctness assumes the caller always reports claimed bits back through `ocfs2_resmap_claimed_bits()`; the cannibalization path trades fairness for simplicity; all algorithms reason over an external live bitmap pointer, so stale bitmap state would poison reservation quality.
- Study notes: The main flow is `ocfs2_resmap_resv_bits()` to choose a window, allocator consumes from the front, then `ocfs2_resmap_claimed_bits()` shrinks/discards the reservation and updates reuse history.
