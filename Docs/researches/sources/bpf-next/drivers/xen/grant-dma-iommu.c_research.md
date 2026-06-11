# Research: sources/bpf-next/drivers/xen/grant-dma-iommu.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/grant-dma-iommu.c`
Purpose: dummy IOMMU driver whose only job is to let Xen grant-DMA devices reuse generic Linux IOMMU DT bindings.

Important symbols/configuration:
- `grant_dma_iommu_ops` only implements `.probe_device`, returning `-ENODEV`.
- Matches DT node `compatible = "xen,grant-dma"`.
- Registers/unregisters an `iommu_device` on platform probe/remove.

Dependencies:
- Linux IOMMU core, OF, platform driver model.

Integration role:
- Enables DT descriptions that point frontend devices at a “grant-dma IOMMU” so `grant-dma-ops.c` can infer backend domids from standard `iommus`/`iommu-map` properties.

Risks:
- This is intentionally a stub; it does not isolate or translate anything.
- Misunderstanding it as a functional IOMMU would be a design error.

Study notes:
- Read together with `grant-dma-ops.c`; alone it looks pointless, but it supplies the DT anchor those ops consume.
