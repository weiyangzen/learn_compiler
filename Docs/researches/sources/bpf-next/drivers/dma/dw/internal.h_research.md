# Research: sources/bpf-next/drivers/dma/dw/internal.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/internal.h`
- Private umbrella header tying the DW AHB DMAC family together: forward declarations, helper prototypes, ACPI/OF registration stubs, and prebuilt `dw_dma_chip_pdata` presets for normal DW, iDMA32, and XBAR variants.
- Important configuration objects are `dw_dma_chip_pdata`, `dw_dma_chip_pdata`, `idma32_chip_pdata`, and `xbar_chip_pdata`, each selecting probe/remove callbacks plus default master indices and platform data.
- Integration role: shared contract between generic core, bus glue, and backend-op implementations.
- Study note: this file is the best high-level map of which variants exist and which backend each bus driver will pick.
