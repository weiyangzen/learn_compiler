# Research: sources/bpf-next/include/linux/mtd/spear_smi.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/spear_smi.h`
- Purpose: platform-data definitions for the SPEAr serial memory interface controller.
- Key symbols: `MAX_NUM_FLASH_CHIP`, `DEFINE_PARTS` helper macro, `struct spear_smi_flash_info`, `struct spear_smi_plat_data`.
- Dependencies/integration: controller probe gets flash geometry, partitions, fast-mode support, and optional DT nodes for up to four chips. Risk/study notes: this header mixes legacy platform data with OF node pointers, reflecting dual discovery paths.
