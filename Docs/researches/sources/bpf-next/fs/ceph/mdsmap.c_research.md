# Research: sources/bpf-next/fs/ceph/mdsmap.c

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/mdsmap.c`
- Purpose: decode and manage the Ceph MDS map, plus pick usable MDS ranks for new metadata requests.
- Important symbols: `ceph_mdsmap_decode()` parses evolving on-wire MDS map formats into `struct ceph_mdsmap`; `ceph_mdsmap_get_random_mds()` chooses a ready rank with laggy-aware fallback; `ceph_mdsmap_is_cluster_available()` summarizes whether metadata service is mount-usable.
- Protocol/configuration: decoding is versioned by both `mdsmap_v` and `mdsmap_ev`; newer encodings add addrvec support, export targets, fs name, damaged state, and max xattr size. The decoder intentionally drops many unsupported fields via `__decode_and_drop_*` helpers rather than fully materializing them.
- Dependencies: depends on Ceph decode/messenger helpers and on `mds_client.h` only for mount namespace validation context. Resulting maps are consumed heavily by `mds_client.c` for session open/reconnect and MDS selection.
- Integration role: supplies authoritative cluster topology, rank state, export-target relationships, laggy flags, and filesystem identity used by request routing and session recovery logic.
- Risks: parser correctness is critical; it mutates `possible_max_rank` after partially decoding rank info, and allocation/freeing of per-rank `export_targets` must stay consistent with version handling. Cluster-availability logic is intentionally conservative and may gate mount/request progress.
- Study notes: pair this with `check_new_map()` in `mds_client.c` to see how decoded map deltas drive reconnects, request waking, and export-target session opens.
