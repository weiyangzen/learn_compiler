# Research: sources/bpf-next/drivers/mtd/devices/docg3.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/docg3.c`
- Purpose: full MTD/NAND-style driver for M-Systems DiskOnChip G3, including page/plane addressing, hardware Hamming+BCH ECC, bad-block-table loading, OOB handling, sysfs protection-key access, and debugfs register inspection.
- Important symbols: `reliable_mode` module parameter changes flash mode and effective geometry; low-level command helpers are `doc_flash_*`, `doc_delay()`, `doc_read_seek()`, and `doc_write_seek()`; data-path entry points are `doc_read_oob()`, `doc_write_oob()`, `doc_erase()`, and `doc_block_isbad()`; probe/lifecycle is `doc_probe_device()`, `docg3_probe()`, `docg3_suspend()`, and `docg3_resume()`.
- Dependencies: register/layout definitions from `docg3.h`, BCH library (`bch_decode`), MTD OOB layout APIs, partition parsing (`cmdlinepart`, `saftlpart`), debugfs, sysfs, tracepoints, and platform-device I/O mapping.
- Integration role: platform driver `"docg3"` that can manage a cascade of up to four “floors”, each exposed as its own `mtd_info`, with one shared BCH engine and lock in `struct docg3_cascade`.
- Risks and study notes: the code explicitly relies on reverse-engineered timing/behavior and assumes a 16-bit bus; `doc_backup_oob()` stores pending OOB state separately from page data and the file comment admits concurrent writers can corrupt that association; the most visible bug in this prompt is probe-time BBT allocation order: `doc_probe_device()` allocates `docg3->bbt` using `docg3->max_block` before `doc_set_driver_info()` sets `max_block`, so the buffer is sized from zero-initialized state and then `doc_reload_bbt()` reads many more pages into it.
