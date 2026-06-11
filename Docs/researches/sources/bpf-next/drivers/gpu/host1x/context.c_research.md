# Research: sources/bpf-next/drivers/gpu/host1x/context.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/context.c`
Implements host1x “memory context devices” used for IOMMU-isolated stream IDs: it creates per-context child `struct device`s from `iommu-map`, configures DMA/IOMMU properties, and allocates/reuses contexts per `(iommu_dev, pid)`. Important symbols are `host1x_memory_context_list_init/free`, `host1x_memory_context_alloc/get/put`; dependencies include DT, DMA/IOMMU helpers, and the context bus type. Integration role: later job submission can choose per-process stream IDs through these context devices. Risks/study notes: probe fails hard if context devices exist but lack IOMMU mapping, and ownership matching is only by `pid` plus same `iommu_dev`, so read this with the hidden `struct host1x_memory_context` definition in mind.
