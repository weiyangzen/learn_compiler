# Research: sources/bpf-next/drivers/gpib/tnt4882/mite.h

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/tnt4882/mite.h`
- Purpose: header for the MITE PCI bridge support, defining the per-device struct, DMA-ring layout, exported helpers, and a large set of MITE register/bit macros.
- Important symbols: `struct mite_struct` carries PCI device pointers, MMIO mappings, physical addresses, a `used` flag, and a large embedded DMA descriptor ring; inline accessors `mite_irq()` and `mite_device_id()` expose PCI metadata.
- Configuration/ABI surface: register offsets such as `MITE_CHOR`, `MITE_CHCR`, `MITE_IODWBSR`, and bitfields like `CHOR_*`, `CHCR_*`, `CR_*`, `WENAB` encode the board-facing programming model for DMA and window setup.
- Dependencies and integration: includes `<linux/pci.h>` and is consumed by both `mite.c` and `tnt4882_gpib.c`.
- Study notes: this header is mostly a hardware register map; only a small visible subset is used in this work item, especially `MITE_IODWBSR`, `WENAB`, and the top-level device helpers.
- Risks: `CHCRPON` references `CHCR_CLR_CONT_IE`, which is not defined in the visible header, suggesting a stale macro or typo in unused register boilerplate; `mite_list_devices()` is declared but not defined in the provided subset.
