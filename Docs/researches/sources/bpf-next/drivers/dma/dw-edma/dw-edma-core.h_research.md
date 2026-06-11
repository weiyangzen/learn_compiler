# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.h`
- Shared private header for the eDMA family, defining the software object model and the hardware abstraction table `struct dw_edma_core_ops`.
- Key concepts are hierarchical transfer objects (`burst` -> `chunk` -> `desc`), channel state enums (`request`, `status`, `dir`, `xfer_type`), IRQ bookkeeping, and inline wrappers around `core_ops` dispatch.
- Integration role: it decouples controller-agnostic queueing in `dw-edma-core.c` from register-model-specific implementations in `dw-edma-v0-core.c` and `dw-hdma-v0-core.c`.
- Risk: `EDMA_LL_SZ` and the region/chunk sizing logic are effectively ABI to the hardware LL memory layout; mismatches here affect both DMA correctness and debugability.
