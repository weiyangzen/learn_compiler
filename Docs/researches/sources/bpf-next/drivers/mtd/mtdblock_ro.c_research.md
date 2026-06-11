# Research: sources/bpf-next/drivers/mtd/mtdblock_ro.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdblock_ro.c`
- Purpose: minimal block-emulation layer with direct 512-byte `mtd_read()`/`mtd_write()` sector access and no eraseblock cache.
- Key symbols/config: `mtdblock_add_mtd()` allocates a plain `mtd_blktrans_dev`, sets `devnum` from `mtd->index`, forces `readonly = 1`, and registers through `add_mtd_blktrans_dev()`.
- Dependencies/integration/risk: uses the same blktrans framework as `mtdblock.c` but strips functionality down to simple per-sector callbacks. Study note: the header says “writable only for RAM”, but the visible code unconditionally marks the disk read-only, so the comment and behavior are not obviously aligned.
