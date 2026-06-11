# Research: sources/bpf-next/fs/ceph/mdsmap.h

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/mdsmap.h`
- Purpose: compact definition of client-visible MDS map structures and accessors.
- Important symbols: `struct ceph_mds_info` stores per-rank address/state/export-target metadata; `struct ceph_mdsmap` stores epoch, session timeouts, pool lists, laggy/damaged flags, and filesystem name; inline helpers `ceph_mdsmap_get_addr`, `ceph_mdsmap_get_state`, and `ceph_mdsmap_is_laggy` are the primary read API.
- Dependencies: depends only on Ceph base types and is referenced by `mds_client.c` and `mdsmap.c`.
- Integration role: defines the routing/topology contract used by session creation, MDS selection, reconnect, and mount availability decisions.
- Risks: comments note this is intentionally a reduced client view of the full map; missing fields are by design, so callers must not assume full cluster semantics live here. `ceph_mdsmap_get_state()` `BUG_ON`s negative indexes, so caller validation matters.
- Study notes: small but important; understanding `m_num_active_mds`, `possible_max_rank`, `m_enabled`, `m_damaged`, and `m_num_laggy` makes the higher-level session logic much easier to follow.
