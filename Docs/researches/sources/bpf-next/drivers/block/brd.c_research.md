# Research: sources/bpf-next/drivers/block/brd.c

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/brd.c`
- Purpose: RAM-backed block device driver implementing in-memory disks via per-device page storage in an `xarray`.
- Important symbols/config: `struct brd_device` owns `brd_pages` and `brd_nr_pages`; module params `rd_nr`, `rd_size`, `max_part`; `brd_submit_bio()` handles reads/writes/discards; `brd_alloc()` creates gendisks with discard and NOWAIT support.
- Dependencies: block layer bio submission API, xarray page store, highmem mapping helpers (`bvec_kmap_local`), debugfs for page-count exposure, boot option `ramdisk_size=` when built-in.
- Integration role: registered on `RAMDISK_MAJOR`; supports eager device creation up to `rd_nr` and lazy on-demand instantiation via `brd_probe(dev_t)` when a device node is accessed. Debugfs exposes per-device allocated-page counts.
- Risks: sparse page allocation means reads from unwritten areas synthesize zeroes, but writes can fail under memory pressure; `REQ_NOWAIT` errors are surfaced specially; discard only frees fully page-aligned/page-covered regions; dynamic device creation relies on `max_part` normalization to avoid `dev_t` aliasing.
- Study notes: the core data path is `brd_submit_bio() -> brd_rw_bvec()`; the main storage invariant is “one xarray slot per backing page indexed by sector >> PAGE_SECTORS_SHIFT”.
