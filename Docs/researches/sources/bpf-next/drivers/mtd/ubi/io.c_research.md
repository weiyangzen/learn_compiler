# Research: sources/bpf-next/drivers/mtd/ubi/io.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/io.c`
- Purpose: core UBI physical-eraseblock I/O layer over MTD. It normalizes raw read/write/erase behavior, validates on-flash EC/VID headers, handles ECC/bitflip distinctions, and provides defensive self-checks around flash operations.
- Important symbols/configuration: `ubi_io_read()`, `ubi_io_write()`, `ubi_io_sync_erase()`, `ubi_io_read_ec_hdr()`, `ubi_io_write_ec_hdr()`, `ubi_io_read_vid_hdr()`, `ubi_io_write_vid_hdr()`. Error taxonomy is UBI-specific (`UBI_IO_FF`, `UBI_IO_BAD_HDR`, `UBI_IO_BITFLIPS`) plus kernel errors like `-EIO`, `-EBADMSG`, `-EROFS`. Header placement depends on `ubi->vid_hdr_offset`, `vid_hdr_aloffset`, `vid_hdr_shift`, `hdrs_min_io_size`, `leb_start`.
- Dependencies: heavily uses `mtd_read()`, `mtd_write()`, `mtd_erase()`, `mtd_block_isbad()`, `mtd_block_markbad()`, CRC32 helpers, and inline helpers/types from `ubi.h` / `ubi-media.h`. Self-checks depend on debug knobs such as `ubi_dbg_chk_io()`, `ubi_dbg_is_*()`.
- Integration role: this is the lowest UBI-owned persistence layer used by attach/scan, EBA, WL, volume table maintenance, and update flows. `wl.c` relies on EC header writing after erase; attach code and metadata management rely on EC/VID parsing being strict and stable.
- Risks: many paths intentionally reinterpret ECC errors if CRC still matches; correctness depends on callers understanding that `UBI_IO_BITFLIPS` is non-fatal but actionable. `nor_erase_prepare()` writes zeroes directly to invalidate headers and is architecture-specific. Self-check allocation paths sometimes degrade softly on OOM (`ubi_self_check_all_ff()` / `self_check_write()` return 0 after allocation failure), so debug verification is best-effort rather than strict.
- Study notes: the VID-buffer alignment trick is central: UBI may read/write a larger aligned buffer and expose only the shifted `struct ubi_vid_hdr *`. Also note the deliberate corruption of the first byte in `ubi_io_read()` before MTD reads, used to catch buggy drivers that report success without filling buffers.
