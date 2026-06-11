# Research: sources/bpf-next/drivers/scsi/nsp32_io.h

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/nsp32_io.h`
- **Purpose:** Inline register access layer for port I/O, MMIO, indexed-register access, and FIFO block transfers.
- **Important symbols/config:** `nsp32_write{1,2,4}`, `nsp32_read{1,2,4}`, `nsp32_index_*`, `nsp32_mmio_*`, and FIFO helpers like `nsp32_fifo_read()`/`nsp32_fifo_write()`.
- **Dependencies/integration:** Used by the PCI driver and debug file; relies on Linux inb/outb/readl/writel primitives and `NSP32_MMIO_OFFSET` from `nsp32.h`.
- **Risks:** MMIO helpers use raw pointer casting and `volatile` rather than `__iomem`-typed wrappers, and port/MMIO access paths are duplicated rather than abstracted behind one runtime-selected interface. The main driver mostly uses port-I/O helpers, so MMIO helpers are present but not the dominant execution path in visible code.
- **Study notes:** Indexed access is central: write the logical register to `INDEX_REG`, then read/write `DATA_REG_*`. That pattern explains many otherwise odd register sequences in `nsp32.c`.
