# Research: sources/bpf-next/include/linux/mtd/ndfc.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/ndfc.h`
- Purpose: register definitions and small config structs for the NDFC NAND controller.
- Key symbols: `NDFC_*` offsets and control bits, `NDFC_MAX_BANKS`, `struct ndfc_controller_settings`, `struct ndfc_chip_settings`.
- Dependencies/integration: provides board/controller drivers with the MMIO programming model. Risk/study notes: bitfields like `NDFC_CCR_ARAC*` encode address-cycle/page-size mode coupling, so wrong mode selection will corrupt addressing.
