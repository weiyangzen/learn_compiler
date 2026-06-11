# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.c`
- Purpose: dmaengine frontend for NXP DPAA2 qDMA over DPDMAI/DPIO, handling channel resource pools, enqueue, completion notification, and MC-object bring-up/teardown.
- Important symbols: `dpaa2_qdma_alloc_chan_resources()`, `dpaa2_qdma_request_desc()`, `dpaa2_qdma_prep_memcpy()`, `dpaa2_qdma_issue_pending()`, `dpaa2_qdma_fqdan_cb()`, `dpaa2_qdma_probe()/remove()/shutdown()`.
- Dependencies/integration: uses virt-dma, DMA pools for frame descriptors/frame lists/source-destination descriptors, DPIO notification store APIs, MC portal APIs, and `dpdmai_*` command wrappers. Completion path matches returned frame descriptors against `comp_used`.
- Risks/study notes: `smmu_disable` is a global static toggle, so one probed device with an IOMMU changes behavior for all instances. Completion lookup is linear across all channels and in-flight descriptors. Probe/remove paths do substantial manual unwind; ordering bugs here would be costly because MC object, DPIO service, and dmaengine registration are tightly coupled.
