# Research: sources/bpf-next/drivers/scsi/pcmcia/nsp_io.h

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_io.h`
- **Purpose:** Inline I/O helpers for the 16-bit NinjaSCSI driver, covering basic port access, indexed registers, FIFO block transfers, and MMIO FIFO helpers.
- **Important symbols/config:** `nsp_write`, `nsp_read`, `nsp_index_read/write`, FIFO helpers `nsp_fifo{8,16,32}_{read,write}`, and MMIO functions like `nsp_mmio_fifo32_read`.
- **Dependencies/integration:** Used by `nsp_cs.c` and debug/message code; relies on register constants from `nsp_cs.h`.
- **Risks:** MMIO helpers use raw pointer arithmetic/casts and omit `__iomem` typing. The same hardware is exposed through several access styles, so correctness depends on the caller choosing a mode consistent with transfer setup.
- **Study notes:** The driver dynamically picks between `MODE_IO8`, `MODE_IO32`, and `MODE_MEM32`; this header contains the actual primitives behind those choices.
