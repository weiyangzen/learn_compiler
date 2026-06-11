# Research: sources/bpf-next/drivers/mtd/nand/raw/denali.h

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/denali.h`
- Purpose: shared register map, bitfield definitions, controller/chip struct definitions, capability flags, and exported core API for Denali frontends.
- Important symbols/config:
  - Register offsets and field macros cover controller configuration, timing, ECC reporting, DMA, per-bank interrupts, and feature discovery.
  - `struct denali_chip_sel` caches per-CS timing register images.
  - `struct denali_chip` wraps `nand_chip` plus a flexible array of chipselect mappings.
  - `struct denali_controller` is the frontend-populated contract for clocks, MMIO regions, IRQ, capabilities, OOB skip, ECC caps, and host/DMA callbacks.
  - Public entry points: `denali_calc_ecc_bytes()`, `denali_chip_init()`, `denali_init()`, `denali_remove()`.
- Dependencies/integration:
  - Included by `denali.c` and frontend drivers; this header is the ABI boundary inside the driver family.
  - Encodes assumptions about controller revisions (`FEATURES`, `REVISION`) and capability flags like `DENALI_CAP_HW_ECC_FIXUP` / `DENALI_CAP_DMA_64BIT`.
- Risks:
  - Field semantics vary by IP revision in a few places (`FEATURES__N_BANKS`, old/new interrupt bits, `ADDR_2_DATA` width), so consumers must interpret macros with version context.
  - The flexible-array/per-bank timing cache means frontend code must size `struct denali_chip` correctly.
- Study notes: treat this as the hardware contract. When reading `denali.c`, cross-reference macros here to understand which register writes are policy vs. hard ABI requirements.
