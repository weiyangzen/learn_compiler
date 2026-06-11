# Research: sources/bpf-next/drivers/mtd/nand/raw/sm_common.h

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/sm_common.h`
Header for SmartMedia/xD helpers and on-flash OOB interpretation.

- `struct sm_oob` documents the packed 16-byte spare-area ABI, including status bytes, two LBA copies, and two ECC triplets.
- Constants define sector/OOB geometry assumptions: `SM_SECTOR_SIZE = 512`, `SM_OOB_SIZE = 16`, `SM_SMALL_PAGE = 256`, `SM_SMALL_OOB_SIZE = 8`, and max zone sizing.
- Exposes `sm_register_device(struct mtd_info *mtd, int smartmedia)` as the public entry point used by media-specific drivers.
- Inline helpers encode format rules rather than controller rules: `sm_sector_valid()` and `sm_block_valid()` use Hamming weight thresholds; `sm_block_erased()` checks for an all-`0xFF` packed OOB pattern.
- Study note: this header is the semantic contract behind `sm_common.c`; the helper logic assumes the packed layout exactly matches what controllers write/read.
