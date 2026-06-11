# Research: sources/bpf-next/drivers/mtd/nand/bbt.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/bbt.c`
- Purpose: in-memory bad-block-table support for generic NAND devices.
- Important symbols/config: `nanddev_bbt_init()` allocates a compact bitmap sized by `fls(NAND_BBT_BLOCK_NUM_STATUS)` bits per eraseblock. `nanddev_bbt_get_block_status()` and `nanddev_bbt_set_block_status()` pack/unpack variable-width status values across `unsigned long` boundaries.
- Dependencies/integration: called from `nanddev_init()` / `nanddev_cleanup()` in `core.c`; queried by `nanddev_isbad()` and `nanddev_isreserved()`.
- Risks: `nanddev_bbt_update()` is a stub returning success, so there is no on-flash BBT persistence here. Any persistence must come from separate bad-block markers or other layers.
- Study notes: this file is mostly bit packing logic; understanding `entry -> bit offset -> possibly spanning two longs` is the key implementation detail.
