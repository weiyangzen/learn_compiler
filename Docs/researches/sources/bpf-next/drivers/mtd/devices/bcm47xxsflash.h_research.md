# Research: sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.h

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.h`
- Purpose: private header for the BCM47xx serial flash driver.
- Important symbols: opcode definitions for ST and Atmel parts, status-bit masks, `enum bcm47xxsflash_type`, and `struct bcm47xxsflash` with function pointers for ChipCommon register I/O plus embedded `mtd_info`.
- Dependencies: Linux MTD core types and BCMA driver internals referenced via forward declaration.
- Integration role: shared constant/ABI surface between `bcm47xxsflash.c` and the BCMA/flash hardware interface.
- Risks and study notes: many opcodes are packed as controller-specific values rather than plain SPI opcodes, so they only make sense in the context of the BCMA flash-control registers.
