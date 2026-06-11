# Research: sources/bpf-next/drivers/dma/amd/ptdma/ptdma-pci.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-pci.c`
- Purpose: PTDMA PCI probe/remove; allocates `pt_device`, maps BARs, acquires MSI-X or MSI, negotiates a 48-bit then 32-bit DMA mask, and invokes `pt_core_init()`.
- Dependencies/integration: hardware transport front-end for the PTDMA core, with BAR selection coming from `pt_dev_vdata` attached to PCI IDs. Risks/study notes: probe failure after IRQ enablement returns through a generic error path without an explicit visible `pt_free_irqs()` call, so partial-failure cleanup should be verified against managed-resource behavior.
