# Research: sources/bpf-next/drivers/accel/habanalabs/common/pci/Makefile

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/pci/Makefile`
- Purpose: declares the common PCI compilation unit list with `HL_COMMON_PCI_FILES := common/pci/pci.o`.
- Integration role: feeds a higher-level Kbuild aggregation step; this file is purely build wiring.
- Study notes: there is only one common PCI object in this subset, so `pci.c` is the entire shared PCI implementation here.
