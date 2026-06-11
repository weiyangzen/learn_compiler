# Research: sources/bpf-next/drivers/iommu/fsl_pamu_domain.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/fsl_pamu_domain.c`
Purpose: hooks PAMU into the generic Linux IOMMU framework by creating domains, attaching/detaching devices, setting LIODN geometry, grouping devices, and exposing stash configuration. Important symbols: `iommu_lock`, `device_domain_lock`, slab caches, `struct iommu_device pamu_iommu`, `fsl_pamu_attach_device()`, `fsl_pamu_platform_attach()`, `fsl_pamu_configure_l1_stash()`, and `pamu_domain_init()`. Dependencies are the low-level PAMU APIs from `fsl_pamu.h`, PCI host-controller helpers, OF `fsl,liodn` properties, and the IOMMU core; integration role is translating Linux domain/device operations into PAACE reprogramming. Risks/study notes: comments explicitly call out API mismatch and broken identity/unmanaged transitions, `pamu_set_liodn()` calls `pamu_config_ppaace()` twice with different permissions/OMI handling, and device ownership is tracked through per-device private pointers plus multiple spinlocks.
