# Research: sources/bpf-next/drivers/mtd/devices/ms02-nv.h

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/ms02-nv.h`
- Purpose: Hardware contract header for MS02-NV layout, CSR bits, SRAM offsets, magic IDs, and driver-private bookkeeping.
- Important symbols: `MS02NV_CSR`, `MS02NV_DIAG`, `MS02NV_MAGIC`, `MS02NV_RAM`, `MS02NV_ID`, `MS02NV_VALID_ID`, `MS02NV_SLOT_SIZE`; `struct ms02nv_private` stores resource handles, raw mapped base, exposed user base, and linked-list pointer.
- Dependencies: Linux `resource` and `mtd_info` types; MIPS/DEC code consumes the constants.
- Integration role: Encodes the ABI between board firmware/hardware and `ms02-nv.c`, especially the reserved low-memory region and status/magic semantics.
- Risks/study notes: comments explain why usable storage starts at `0x001000`, not `0x000400`; `MS02NV_DIAG_SIZE_SHIFT` is a left-shift amount, so size extraction is somewhat non-obvious and worth tracing when auditing probe logic.
