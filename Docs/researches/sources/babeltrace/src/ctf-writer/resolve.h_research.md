# Research: sources/babeltrace/src/ctf-writer/resolve.h

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/resolve.h`
- Purpose: declaration surface for the resolver and its per-scope flags.
- Important symbols: `enum bt_ctf_resolve_flag` and `bt_ctf_resolve_types(...)`.
- Dependencies and role: includes both public and internal field-type headers plus `values.h`; callers pass the available scope roots and choose which ones to resolve.
- Risks/study notes: the contract explicitly assumes no shared references to sequence/variant field types across the provided roots, because resolving mutates those types in place rather than cloning them.
