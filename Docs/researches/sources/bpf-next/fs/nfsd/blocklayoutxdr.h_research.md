# Research: sources/bpf-next/fs/nfsd/blocklayoutxdr.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/blocklayoutxdr.h`
- Purpose: Shared declarations and wire-structure definitions for NFSD block/scsi layout XDR handling.
- Important symbols/configuration: Defines on-wire size constant `PNFS_BLOCK_LAYOUT4_SIZE`, extent/range/layout/deviceaddr structs, and `PNFS_BLOCK_UUID_LEN` cap; declares encode/decode entry points.
- Dependencies/integration: Included by layout implementation and XDR codec units.
- Risks/study notes: The flexible-array structs (`extents[]`, `volumes[]`) are counted by explicit `nr_*` fields; allocation code in `.c` uses this contract heavily.
