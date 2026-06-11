# Research: sources/bpf-next/include/uapi/linux/affs_hardblocks.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/affs_hardblocks.h`
- Purpose: Amiga AFFS/RDB on-disk hardblock definitions.
- Important symbols/configuration: big-endian `struct RigidDiskBlock` and `struct PartitionBlock`; magic IDs `IDNAME_RIGIDDISK` (`"RDSK"`) and `IDNAME_PARTITION` (`"PART"`); `RDB_ALLOCATION_LIMIT`.
- Dependencies/integration: filesystem/partitioning tools use these to parse Amiga rigid disk blocks.
- Risks: strict big-endian interpretation; no packing annotations, so consumers must rely on the defined field ordering matching the expected disk format.
- Study notes: primarily binary-layout metadata for legacy media tooling.
