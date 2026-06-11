# Research: sources/bpf-next/include/linux/mtd/sh_flctl.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/sh_flctl.h`
- Purpose: hardware definitions and private state for the SuperH FLCTL NAND controller.
- Key symbols: register accessor macros, control bitfields, ECC result enum, `struct sh_flctl` with embedded `nand_chip`, DMA channels, sequencing state, and `struct sh_flctl_platform_data`.
- Dependencies/integration: raw NAND controller driver uses this to program FLCTL, manage DMA, and expose partitions. Risk/study notes: the private struct stores command-sequencing shadow state (`seqin_*`, `erase1_*`, address-count bits), indicating the driver builds multi-step operations manually.
