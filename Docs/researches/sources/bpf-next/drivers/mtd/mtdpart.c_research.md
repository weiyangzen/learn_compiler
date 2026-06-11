# Research: sources/bpf-next/drivers/mtd/mtdpart.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdpart.c`
- Purpose: MTD partitioning layer, including static partition creation, recursive subpartition support, parser registration/dispatch, and DT partition discovery.
- Key symbols/config: `allocate_partition()` handles `MTDPART_OFS_APPEND/NXTBLK/RETAIN` and `MTDPART_SIZ_FULL`, computes child geometry/flags, and may force read-only on alignment violations; `add_mtd_partitions()` registers children and optionally feeds them into virtual-concat discovery; parser support revolves around `struct mtd_part_parser`, `parse_mtd_partitions()`, and OF/fixed-partitions fallback.
- Dependencies/integration/risk: tightly coupled to `mtdcore`, OF, parser modules, and optional virtual concat. Study note: this file is where user-visible partition naming/order is fixed, and where many “partition extends past end / not erase-aligned / disabled but still registered for ordering” behaviors originate.
