# Research: sources/bpf-next/drivers/dma/idma64.h

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idma64.h`
Register map, bitfields, descriptor structs, helper macros, and chip/channel/device containers for iDMA64. ABI-relevant pieces are `struct idma64_lli`, `struct idma64_hw_desc`, and the register-format macros that build CTL/CFG fields for peripheral transfers. Integration role is to support `idma64.c` with typed MMIO helpers, channel/global register access wrappers, and the public `struct idma64_chip` handoff model. Study note: 64-bit register access is explicitly non-atomic lo-hi, which matters for architecture assumptions and debug interpretation.
