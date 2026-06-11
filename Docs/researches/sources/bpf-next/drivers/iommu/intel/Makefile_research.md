# Research: sources/bpf-next/drivers/iommu/intel/Makefile

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/intel/Makefile`
Purpose: object list for the Intel IOMMU driver. Important details: core always builds `iommu.o pasid.o nested.o cache.o prq.o`, while `dmar.o`, `perf.o`, `debugfs.o`, `svm.o`, `irq_remapping.o`, and `perfmon.o` are config-gated. Integration role: confirms `cache.c` is a core VT-d component, not an optional extension. Study note: this file is the quick map for where to look next when tracing Intel IOMMU features.
