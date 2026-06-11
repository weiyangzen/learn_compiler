# Research: sources/bpf-next/fs/xfs/scrub/alloc_repair.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/alloc_repair.c`

Purpose: Reconstructs free-space btrees from reverse mappings, stages new bnobt/cntbt trees, installs them, updates AGF accounting, and reaps old trees.

Important symbols/configuration:
- `struct xrep_abt` is the central repair state: old `OWN_AG` blocks, exclusions, staged new btrees, free-space record array, counts.
- `xrep_setup_ag_allocbt` flushes busy extents before repair.
- `xrep_abt_find_freespace` derives free extents from gaps in the rmapbt plus subtraction of rmapbt/AGFL/metadata-owned blocks.
- `xrep_abt_reserve_space` iteratively steals space from free records for new btree blocks based on computed bulk-load geometry.
- `xrep_abt_build_new_trees` sorts records, stages cntbt and bnobt, updates alternate per-AG btree heights, bulk-loads, commits staged roots, and resets AGF counters.
- `xrep_revalidate_allocbt` re-scrubs both trees after rebuild.

Dependencies/integration:
- Heavy use of `xfarray`, `xagb_bitmap`, `xrep_newbt`, `xrep_reap_agblocks`, and reverse-mapping queries.
- Requires `rmapbt`; uses `ino_cur`, `refc_cur`, AGFL reader, and AG header state in `sc->sa`.
- Updates in-core AGF state via `xrep_reinit_pagf` and uses deferred frees/rmaps.

Risks:
- The algorithm depends on correctly distinguishing former bnobt/cntbt blocks from all `OWN_AG` blocks, which also include rmapbt and AGFL.
- Reservation loop mutates the free-record array while repeatedly recomputing geometry; ordering/resort correctness matters.
- Alternate btree height fields (`pagf_repair_*`) are a compatibility hack to avoid verifier failures while old blocks are still in AIL.

Study notes:
- The large comment block at top is important; it explains the bitmap subtraction model and why repair tracks `OWN_AG` space this way.
- Follow the flow: collect free extents -> reserve new-tree space -> bulk load staged trees -> update counters -> reap old tree blocks.
