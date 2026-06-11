# Research: sources/bpf-next/block/partitions/aix.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/aix.c`
- Purpose: parses AIX LVM metadata to expose contiguous logical volumes as partitions.
- Important symbols: on-disk structs `lvm_rec`, `vgda`, `lvd`, `lvname`, `ppe`, `pvd`; helpers `read_lba()`, `alloc_pvd()`, `alloc_lvn()`, main entry `aix_partition()`.
- Dependencies: raw sector reads through `read_part_sector()`, kernel allocation helpers, endian conversion, `put_partition()`/`seq_buf` reporting.
- Integration role: unlike simple partition-table parsers, this interprets higher-level LVM metadata and only emits contiguous LVs as block partitions.
- Risks/study notes: only version-1 AIX LVM header is recognized; non-contiguous logical volumes are warned about and not represented as normal partitions; parser assumes enough metadata fits into kmalloc’d structures.
