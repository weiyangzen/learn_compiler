# Research: sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.c`
- Purpose: serial-flash MTD driver for BCMA-attached Broadcom/BCM47xx systems, supporting both ST-style and Atmel-style flash command sets through ChipCommon registers.
- Important symbols: `bcm47xxsflash_cmd()` and `bcm47xxsflash_poll()` abstract controller command execution; `bcm47xxsflash_erase/read/write` implement MTD ops; `bcm47xxsflash_write_st()` and `_write_at()` handle vendor-specific program flows; `bcm47xxsflash_bcma_probe()` sets up MMIO windowing and registers partitions via `"bcm47xxpart"`.
- Dependencies: BCMA ChipCommon register accessors, platform resources, MTD partition parsing, and constants from `bcm47xxsflash.h`.
- Integration role: platform driver `"bcma_sflash"` that fills an embedded `mtd_info` inside `struct bcm47xxsflash`.
- Risks and study notes: reads beyond the 16 MiB direct window fall back to byte-by-byte indirect access; cacheability of the mapped window is chip-revision dependent; `bcm47xxsflash_read()` returns `orig_len` instead of `0` on success, which looks inconsistent with normal MTD callback conventions and is worth checking against callers.
