# Research: sources/bpf-next/drivers/dma/dw-edma/Makefile

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/Makefile`
- Build graph for the eDMA subtree: `dw-edma.o` always includes `dw-edma-core.o`, `dw-edma-v0-core.o`, and `dw-hdma-v0-core.o`, with debugfs objects conditionally added under `CONFIG_DEBUG_FS`; `dw-edma-pcie.o` is built separately for `CONFIG_DW_EDMA_PCIE`.
- Integration implication: core abstraction is shared across both eDMA v0 and HDMA v0 register models, and debugfs is deliberately optional.
- Study note: seeing both `dw-edma-v0-*` and `dw-hdma-v0-*` compiled into the same core explains the runtime `mf` dispatch in later files.
