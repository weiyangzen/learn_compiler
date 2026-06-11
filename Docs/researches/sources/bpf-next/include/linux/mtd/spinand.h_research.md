# Research: sources/bpf-next/include/linux/mtd/spinand.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/spinand.h`
- Purpose: SPI NAND core interface, operation templates, manufacturer/chip descriptors, and device object.
- Key symbols: many `SPI_MEM_OP` template macros for SDR/ODTR variants, feature/status register bits, timing constants, manufacturer tables, `struct spinand_info`, `struct spinand_device`, OTP descriptors, op-variant helpers, and public page/register/OTP operations.
- Dependencies/integration: layers NAND semantics onto `spi-mem`; chip tables declare memory organization, ECC requirements, cache-read/write variants, optional vendor ops, OTP/read-retry behavior. Risk/study notes: the core chooses among operation variants based on controller capability, and ODTR vs SSDR mode changes opcode/address/data templates substantially.
