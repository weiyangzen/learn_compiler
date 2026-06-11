# Research: sources/bpf-next/drivers/mtd/mtdblock.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdblock.c`
- Purpose: writable block-emulation layer for generic MTDs, implementing 512-byte sectors on top of eraseblock-oriented flash.
- Key symbols/config: `mtdblk_dev` adds an eraseblock cache (`cache_data`, `cache_offset`, `cache_state`) over `mtd_blktrans_dev`; `do_cached_write()` performs read-modify-write by erase sector; `write_cached_data()` flushes dirty cache with `erase_write()`.
- Dependencies/integration/risk: plugs into `module_mtd_blktrans(mtdblock_tr)` and relies on `mtd_blkdevs.c` for block-device plumbing. Study note: the entire design is a compromise for NOR-like media; on NAND it warns users toward UBI block devices, and cache invalidation intentionally drops back to `STATE_EMPTY` after flush to avoid coherence assumptions.
