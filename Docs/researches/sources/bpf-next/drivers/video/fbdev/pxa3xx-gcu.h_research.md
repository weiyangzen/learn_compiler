# Research: sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.h

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.h`
- Purpose: Shared userspace/kernel ABI header for the PXA3xx GCU miscdevice.
- Important symbols/config:
  - `PXA3XX_GCU_BUFFER_WORDS`, `PXA3XX_GCU_BATCH_WORDS`, `PXA3XX_GCU_SHARED_MAGIC`.
  - `struct pxa3xx_gcu_shared` contains the ring buffer, `hw_running`, physical address, counters/statistics, and ABI magic.
  - IOCTL definitions: `PXA3XX_GCU_IOCTL_RESET`, `PXA3XX_GCU_IOCTL_WAIT_IDLE`.
- Dependencies/integration:
  - Included by `pxa3xx-gcu.c`; intended to be shared with userspace counterpart.
  - `PXA3XX_GCU_SHARED_MAGIC` is the explicit ABI version guard.
- Risks:
  - Layout stability matters; changing struct fields or magic breaks existing userspace.
  - Uses native C types like `bool` and `unsigned long`, so ABI shape depends on architecture/compiler assumptions.
- Study notes:
  - Treat this as ABI, not just internal declarations.
  - `buffer_phys` inside the shared struct explains why reset seeds the shared block before hardware start.
