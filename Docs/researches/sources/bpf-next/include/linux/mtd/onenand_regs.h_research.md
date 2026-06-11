# Research: sources/bpf-next/include/linux/mtd/onenand_regs.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/onenand_regs.h`
- Purpose: OneNAND register map, command values, and bitfield constants.
- Key symbols: translated register addresses through `ONENAND_MEMORY_MAP()`, command opcodes, SYS_CFG/CTRL/INT/ECC status bits, device-id interpretation bits, OTP offsets.
- Dependencies/integration: consumed directly by OneNAND controller/chip code. Risk/study notes: all addresses are word-address translated (`<< 1`), an easy source of mistakes if compared against datasheets using raw word indices.
