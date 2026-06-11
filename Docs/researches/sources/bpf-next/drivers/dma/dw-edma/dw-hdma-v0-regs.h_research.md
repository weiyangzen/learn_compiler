# Research: sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-regs.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-hdma-v0-regs.h`
- Register and LL layout header for HDMA v0: defines per-channel register block, interrupt/control bits, and the packed LL/LLP structures used by the HDMA backend.
- Important constants include stop/abort interrupt enable/mask bits, linked-list enable, consumer-cycle bits, and doorbell start semantics.
- Integration role: direct MMIO/descriptor ABI for `dw-hdma-v0-core.c` and its debugfs file.
- Risk: HDMA uses a different per-channel status/interrupt model from eDMA v0; confusing these headers would break both completion handling and non-LL startup.
