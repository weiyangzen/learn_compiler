# Research: sources/bpf-next/drivers/infiniband/hw/irdma/osdep.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/osdep.h`
- Purpose: OS abstraction header for Linux-specific DMA/memory structs and platform service prototypes.
- Important symbols: `struct irdma_dma_mem`, `struct irdma_virt_mem`, and wrappers/prototypes for MMIO (`wr32`, `rd32`, `rd64`), VM page mapping, CQP/HMC helpers, termination helpers, and refcount helpers.
- Dependencies: imported by low-level implementation files such as `hmc.c`, `pble.c`, and generation-specific HW code.
- Integration role: bridges generic/sc-layer code to Linux kernel primitives without exposing all Linux details in every shared header.
- Risks/study notes: many helpers declared here are central to hidden code paths not included in this prompt, so this header is a good index for what platform functions exist outside this subset.
