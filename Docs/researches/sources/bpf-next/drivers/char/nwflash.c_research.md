# Research: sources/bpf-next/drivers/char/nwflash.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/nwflash.c`
- Purpose: NetWinder flash-ROM driver exposing the system flash as a writable misc device, with chip erase/program logic.
- Important symbols: gating flags `gbWriteEnable`/`gbWriteBase64Enable`; chip helpers `get_flash_id`, `erase_block`, `write_block`, `kick_open`; user entry points `flash_ioctl`, `flash_read`, `flash_write`, `flash_llseek`.
- Dependencies/configuration: hardware-specific to NetWinder/DEC21285 (`machine_is_netwinder()`, `DC21285_FLASH`, CPLD/CSR registers from `asm/nwflash.h`); uses `ioremap`, raw MMIO, and direct flash command sequences.
- Integration role: low-level firmware update path; `nwflash_init()` detects flash size/ID, maps 4 MiB window, and registers misc node `nwflash`.
- Risks/study notes: explicitly dangerous because it can brick the platform; write path erases whole 64 KiB blocks, retries aggressively, and depends on global enable ioctls rather than capabilities; locking is split between `flash_mutex` and `nwflash_mutex`, with policy state and I/O state separated.
