# Research: sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-isc-regs.h

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-isc-regs.h`
Register map and bitfield definitions for the ISC family, including product-specific offsets for CSC/CBC/SUB/RLP/HIS/DMA/version blocks. This file is the hardware ABI reference for the base/clock/per-SoC code, covering pipeline enables, histogram modes, DMA layouts, clock bits, and format packing modes. Study note: many higher-level behaviors in `atmel-isc-base.c` are just orchestrated writes against these macros. Visible risk: some macro names are inconsistent (`ISC_PFG_CFG0_*` vs `PFE`), so grep-based auditing needs care.
