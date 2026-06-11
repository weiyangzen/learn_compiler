# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_bbt.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_bbt.c`
- Purpose: bad-block-table management for raw NAND, including RAM BBT creation, optional flash-backed mirrored BBTs, reserved-block marking, and BBT updates when blocks wear out.
- Important symbols/configuration: 2-bit encodings in `BBT_BLOCK_*`; table accessors `bbt_get_entry()`/`bbt_mark_entry()`; discovery and load via `search_bbt()`, `read_bbt()`, `read_abs_bbt()`; creation/update via `create_bbt()`, `write_bbt()`, `check_create()`, `nand_update_bbt()`; exported entry points `nand_create_bbt()`, `nand_isbad_bbt()`, `nand_markbad_bbt()`.
- Dependencies: MTD read/write/OOB APIs, `nand_erase_nand()`, `nand_markbad_bbm()`, device geometry from `nand_chip`, and descriptor policy in `nand_bbt_descr`.
- Integration role: `nand_base.c` delegates bad-block queries and updates here once `chip->bbt` exists. This file also reserves BBT storage blocks in-memory so generic erase/write paths can reject them.
- Risks: flash BBT and RAM BBT use different 2-bit meanings, so conversions matter. Version/mirror handling is subtle, ECC bitflips on stored BBTs can trigger rewrites, and `NAND_BBT_NO_OOB` moves markers/version bytes into data space, changing layout assumptions.
- Study notes: the default policy is mirrored flash BBTs near the end of each chip when `NAND_BBT_USE_FLASH` is set; otherwise it scans BBMs into a RAM-only BBT. `mark_bbt_region()` is the protection step that turns BBT storage blocks into reserved blocks in the in-memory map.
