# Research: sources/bpf-next/drivers/i3c/internals.h

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/internals.h`
- Purpose: private declarations shared between I3C core source files plus inline FIFO helpers.
- Important symbols/config: runtime-PM helpers, bus read/write lock helpers, locked device operations, `i3c_writel_fifo()` and `i3c_readl_fifo()`.
- Dependencies: `linux/i3c/master.h`, MMIO helpers, and `memcpy`.
- Integration role: defines the internal contract between `device.c`, `master.c`, and hardware drivers that use the FIFO helpers.
- Risks: FIFO helpers rely on pointer arithmetic on `void *`/`const void *` as used in kernel style; incorrect `nbytes` or FIFO width assumptions would silently corrupt tail bytes.
- Study notes: the helpers deliberately use `writesl()/readsl()` even for tail fragments to preserve FIFO byte order on big-endian systems.
