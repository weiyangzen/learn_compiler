# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_compat.h

Source group: `group-003221-5a9d0dc9d788`
Grouped report: `Docs/researches/groups/group-003221-5a9d0dc9d788_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_compat.h`
- Purpose: endianness-aware helpers for copying to and from lpfc “SLIM” I/O memory.
- Important symbols:
  - `lpfc_memcpy_to_slim`
  - `lpfc_memcpy_from_slim`
- Configuration details:
  - On big-endian builds, both helpers operate in 32-bit steps with `writel`/`readl` and explicit flush reads.
  - On little-endian builds, writes use `__iowrite32_copy`; reads use `memcpy_fromio`.
- Dependencies and integration:
  - Depends on Linux I/O memory primitives and `asm/byteorder.h`.
  - Intended as a portability shim for hardware memory access sites elsewhere in lpfc.
- Risks:
  - Helpers only process `bytes / sizeof(uint32_t)` on write; callers must supply word-aligned lengths or lose tail bytes.
  - Big-endian behavior assumes SLIM contents are little-endian longwords and that 32-bit access granularity is correct for all call sites.
- Study notes:
  - Small file, but important for understanding how legacy lpfc code hides host-endian differences around MMIO buffer access.
