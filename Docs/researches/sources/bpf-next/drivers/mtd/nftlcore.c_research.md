# Research: sources/bpf-next/drivers/mtd/nftlcore.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nftlcore.c`
- Purpose/integration: block-translation driver for legacy NAND Flash Translation Layer on DiskOnChip devices; attaches only to NAND MTDs named `"DiskOnChip"`, mounts via `NFTL_mount()`, provides 512-byte sector read/write, OOB helpers, geometry, chain folding, free-block selection, and block translation registration.
- Dependencies/risks/study: depends on `nftlmount.c` routines, raw MTD OOB operations, and `mtd_blktrans`; this is legacy, stateful recovery code with many hand-rolled invariants (`MAX_LOOPS`, chain traversal, fold-in-place/out-of-place). Risk surface is high: silent corruption paths, power-fail recovery, and extensive mutable metadata in OOB.
