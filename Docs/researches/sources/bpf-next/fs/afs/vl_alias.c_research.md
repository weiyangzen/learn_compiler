# Research: sources/bpf-next/fs/afs/vl_alias.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/vl_alias.c`
- Purpose: detects whether a newly discovered cell is an alias of an existing cell.
- Important symbols/configuration: `afs_cell_detect_alias()`, `yfs_check_canonical_cell_name()`, `afs_compare_cell_roots()`, `afs_query_for_alias()`, volume/server/address comparison helpers.
- Dependencies: YFS VL capability to ask canonical cell name, temporary volume creation, cell list traversal, server-list and endpoint-state comparison.
- Integration role: reduces duplicate cell identities by linking aliases to a master `afs_cell`, which then affects mount validation and key selection.
- Risks: alias detection is heuristic when canonical YFS naming is unavailable; comparison depends on matching volume IDs and overlapping endpoint peer pointers, not just names; some paths intentionally ignore cells without certain sampled volumes.
- Study notes: this is an identity-reconciliation layer above raw DNS/VL discovery; useful when reasoning about why mount validation may switch `ctx->cell`.
