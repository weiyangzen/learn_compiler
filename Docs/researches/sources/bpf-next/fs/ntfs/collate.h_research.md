# Research: sources/bpf-next/fs/ntfs/collate.h

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/collate.h`
- Purpose: declaration header for collation support and supported-rule probing.
- Important symbols/configuration: `ntfs_is_collation_rule_supported()` filters allowed rule constants and value ranges; `ntfs_collate()` is the exported comparator.
- Dependencies: includes `volume.h` for NTFS types and constants.
- Integration role: lets callers validate a rule before attempting to use `ntfs_collate()`.
- Risks: support check is whitelist-based and tied to specific numeric ranges; any new on-disk rule would need explicit addition here.
- Study notes: the support helper complements, but does not replace, the runtime switch in `collate.c`.
