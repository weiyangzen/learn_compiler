# Research: sources/bpf-next/drivers/video/fbdev/sbuslib.h

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/sbuslib.h`
- Purpose: public helper header for SBUS fb drivers.
- Important symbols: `struct sbus_mmap_map`, `SBUS_MMAP_FBSIZE()`, `SBUS_MMAP_EMPTY`, helper prototypes, and `FB_DEFAULT_SBUS_OPS(__prefix)` macro family that assembles fb_ops entries for drivers implementing `__prefix_sbusfb_ioctl` / `__prefix_sbusfb_mmap`.
- Integration/study note: this header is the reuse point that lets multiple SBUS drivers share mmap/ioctl plumbing while still supplying device-specific top-level handlers. The macroized `fb_ops` contract is the key integration surface.
