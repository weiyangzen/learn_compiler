# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.h

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.h`
- Purpose: constant definitions for 64-bit PCI/subsystem IDs and masks used to match supported AIC79xx devices.
- Important symbols: mask constants `ID_ALL_MASK`, `ID_ALL_IROC_MASK`, `ID_DEV_VENDOR_MASK`, `ID_9005_GENERIC_MASK`; device IDs for generic chips (`ID_AIC7901`, `ID_AIC7901A`, `ID_AIC7902`) and branded boards like `ID_AHA_29320*` and `ID_AHA_39320*`.
- Dependencies: consumed by both Linux PCI glue and portable PCI configuration code; no functions or structs beyond macro values.
- Integration role: provides the stable ID vocabulary used by `ahd_linux_pci_id_table` and `ahd_pci_ident_table`.
- Risks: wrong masks would overmatch OEM variants or miss devices entirely; since generic IDs intentionally mask some fields, collisions are possible if future devices reuse those encodings.
- Study notes: compare these IDs with the matching tables in `aic79xx_osm_pci.c` and `aic79xx_pci.c` to see the distinction between Linux modalias matching and internal product-description matching.
