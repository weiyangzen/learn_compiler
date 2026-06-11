# Research: sources/bpf-next/block/partitions/amiga.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/amiga.c`
- Purpose: parses Amiga Rigid Disk Block (RDB) partition tables.
- Important symbols: `checksum_block()`, `amiga_partition()`, imported AFFS structures `RigidDiskBlock` and `PartitionBlock`; magic environment indices `NR_HD`, `NR_SECT`, `LO_CYL`, `HI_CYL`.
- Dependencies: AFFS hardblock definitions, overflow helpers, generic partition read/add helpers.
- Integration role: reads RDB from early sectors, validates checksums, walks linked partition blocks, and creates Linux partitions with extra filesystem-type diagnostics in the probe log.
- Risks/study notes: arithmetic is heavily guarded because RDB fields can imply huge geometries; parser tolerates one historical corruption pattern at offset `0xdc`; only up to 16 partitions are walked in this implementation.
