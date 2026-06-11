# Research: sources/bpf-next/drivers/mtd/inftlcore.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/inftlcore.c`
- Core INFTL block-translation driver for DiskOnChip NAND devices. Key entry points are `inftl_add_mtd()`, `inftl_remove_dev()`, sector I/O helpers (`inftl_readblock()`, `inftl_writeblock()`), OOB helpers, free-block allocation (`INFTL_findfreeblock()`/`INFTL_makefreeblock()`), chain folding (`INFTL_foldchain()`), and `mtd_blktrans_ops inftl_tr`.
- Integration is through the MTD block translation layer and on-media metadata in OOB (`struct inftl_oob`, `struct inftl_bci`). Main risks visible here are heuristic/fake CHS geometry, no wear-leveling beyond “fold longest chain”, many write paths ignore lower-level write return codes, and recovery logic relies heavily on chain consistency plus `MAX_LOOPS` loop guards.
