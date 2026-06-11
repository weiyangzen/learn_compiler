# Research: sources/bpf-next/drivers/video/fbdev/core/cfbmem.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/cfbmem.h`
Purpose: low-level I/O-memory access helpers and `struct fb_address` abstraction used by the generic `cfb_*` drawing engines. Important symbols/config: `fb_address_init()`, `fb_write_offset()`, `fb_read_offset()`, word-size-dependent 32/64-bit accesses. Dependencies/integration: included by draw headers, assumes `screen_base` may be unaligned and normalizes to machine-word access. Risks: correctness depends on pointer arithmetic over `void __iomem *` and host word size; any misuse in callers can misalign pixel math globally. Study notes: this is the physical access layer beneath all I/O-memory generic raster ops.
