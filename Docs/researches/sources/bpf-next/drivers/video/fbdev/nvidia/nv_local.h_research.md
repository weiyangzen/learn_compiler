# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_local.h

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_local.h`
- Purpose: local hardware access and DMA submission macro layer for the NVIDIA fb driver.
- Important symbols: raw MMIO macros `NV_WR08/16/32`, `NV_RD08/16/32`; VGA MMIO helpers `VGA_WR08`, `VGA_RD08`; DMA helpers `NVDmaNext`, `NVDmaStart`, `WRITE_PUT`, `READ_GET`; endian-sensitive `reverse_order()`.
- Dependencies: assumes memory-mapped I/O access, `struct nvidia_par` DMA ring fields, and little-endian bit reversal support from `<linux/bitrev.h>`.
- Integration role: shared substrate for `nv_setup.c`, `nv_hw.c`, `nv_accel.c`, and `nvidia.c`; centralizes the push-buffer protocol and I/O ordering/fencing.
- Risks: macros have side effects and weak type safety; `WRITE_PUT` includes architecture-specific fence behavior (`outb` on i386, `mb()` elsewhere); endian handling is explicit and easy to miss when tracing mono image expansion or cursor upload.
- Study notes: understanding `NVDmaStart`/`WRITE_PUT` is essential for accel analysis; `reverse_order()` explains why some monochrome bitstreams are transformed before upload.
