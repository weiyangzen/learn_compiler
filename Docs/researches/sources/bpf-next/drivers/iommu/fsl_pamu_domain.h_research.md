# Research: sources/bpf-next/drivers/iommu/fsl_pamu_domain.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/fsl_pamu_domain.h`
Purpose: tiny shared header for PAMU domain bookkeeping. Important symbols are `struct fsl_dma_domain` and `struct device_domain_info`, which connect Linux `iommu_domain` state to LIODN-bearing devices and stash configuration. Dependencies are just `fsl_pamu.h` and generic kernel list/spinlock/IOMMU types; integration-wise every attach/detach path in `fsl_pamu_domain.c` uses these records. Study note: the model is one domain with a linked list of devices, each potentially with multiple LIODNs but only one `dev_iommu_priv` anchor.
