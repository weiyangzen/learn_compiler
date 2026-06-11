# Research: sources/bpf-next/drivers/mtd/devices/block2mtd.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/block2mtd.c`
- Purpose: emulates an `MTD_RAM` device on top of a writable block device by manipulating the block device’s page cache.
- Important symbols: `struct block2mtd_dev`, `_block2mtd_read/write/erase`, `add_device()`, `block2mtd_setup2()`, and the `block2mtd=` module parameter parser.
- Dependencies: block layer file opens (`bdev_file_open_by_path`/early boot fallback), page-cache APIs, dirty-page writeback throttling, MTD registration, and late initcall/module-exit lifecycle.
- Integration role: user-configurable bridge for testing MTD-aware filesystems/tools on ordinary block devices; it registers one or more synthetic MTDs at runtime.
- Risks and study notes: semantics are RAM-like, not NOR/NAND-like; writes and erases mutate cached pages and rely on later block sync, so power-failure behavior is not flash-like; the comment mentions a timeout parameter, but the current parser only accepts up to three comma-separated fields (`dev`, optional erase size, optional label), so the interface/comments are slightly out of sync.
