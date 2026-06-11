# Research: sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/main.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/main.c`
- Purpose: BCMA-platform probe/remove wrapper for BCM47xx NAND.
- Important flow: allocates `struct bcm47xxnflash`, binds controller data to `nand_chip`, derives `bcma_drv_cc` from platform data, dispatches to BCM4706-specific init when chip ID matches, then registers partitions through `mtd_device_parse_register()`.
- Dependencies: BCMA platform data (`struct bcma_nflash`), the BCM4706 ops initializer, and the MTD partition parser `"bcm47xxpart"`.
- Integration role: very thin top-level driver; all real NAND semantics live in `ops_bcm4706.c`.
- Risks/study notes: only BCM4706 is supported; unsupported chips fail probe with `-ENOTSUPP`; teardown uses `nand_cleanup()` after unregister as expected.
