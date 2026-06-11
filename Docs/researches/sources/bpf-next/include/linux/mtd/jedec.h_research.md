# Research: sources/bpf-next/include/linux/mtd/jedec.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/jedec.h`
- Purpose: JEDEC parameter-page definitions for NAND devices.
- Key symbols: packed `struct jedec_ecc_info`, packed `struct nand_jedec_params`, feature bits like `JEDEC_FEATURE_16_BIT_BUS`, optional command bitmap `JEDEC_OPT_CMD_READ_CACHE`.
- Dependencies/integration: consumed by raw NAND identification code alongside ONFI parsing. Risk/study notes: structures are explicitly `__packed` and little-endian typed, so parsing must respect wire layout exactly.
