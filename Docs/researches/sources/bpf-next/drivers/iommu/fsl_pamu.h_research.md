# Research: sources/bpf-next/drivers/iommu/fsl_pamu.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/fsl_pamu.h`
Purpose: hardware contract header for PAMU, defining register offsets, PAACE/OME layouts, bitfield helpers, constants, and exported control APIs. Important symbols include `set_bf/get_bf`, `struct paace`, `struct ome`, `PAACT_SIZE`/`SPAACT_SIZE`/`OMT_SIZE`, operation encoding constants, and function prototypes used by both probe and domain code. Dependencies are Linux IOMMU core types, PCI types, and architecture stash definitions; integration-wise this file is the ABI between the low-level PAMU programming path and higher-level domain management. Risks/study notes: many limits are hard-coded (`PAACE_NUMBER_ENTRIES`, `SPAACE_NUMBER_ENTRIES`, 16 OME entries), so review hardware assumptions here first when debugging sizing or translation issues.
