# Research: sources/bpf-next/drivers/mtd/devices/serial_flash_cmds.h

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/serial_flash_cmds.h`
- Purpose: Shared opcode/feature-flag definitions for generic serial flash and SFDP-style capability handling.
- Important symbols: program opcodes like `SPINOR_OP_WRITE_*`; capability flags grouped by single/dual/quad I/O (`FLASH_FLAG_READ_FAST`, `FLASH_FLAG_SE_4K`, `FLASH_FLAG_32BIT_ADDR`, `FLASH_FLAG_READ_1_4_4`, `FLASH_FLAG_WRITE_1_4_4`, etc.).
- Dependencies: Consumed by controller/flash drivers such as `st_spi_fsm.c`.
- Integration role: Common vocabulary for matching flash feature sets to controller sequence templates.
- Risks/study notes: flags are bitfield groups, not enums, so callers rely on mask composition and exact bit positions; naming mixes command and capability concepts, which matters when extending tables.
