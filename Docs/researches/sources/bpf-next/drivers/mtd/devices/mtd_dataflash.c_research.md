# Research: sources/bpf-next/drivers/mtd/devices/mtd_dataflash.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/mtd_dataflash.c`
- Purpose: SPI MTD driver for Atmel AT45 DataFlash chips, including legacy status-byte identification, JEDEC-based probe, erase/read/write, and optional OTP support.
- Important symbols: `struct dataflash` embeds command buffer, geometry, mutex, SPI handle, and `mtd_info`; `dataflash_read()/write()/erase()` implement MTD ops using DataFlash buffer/program commands; `jedec_probe()` and `jedec_lookup()` select geometry/page mode from `dataflash_data[]`; `otp_setup()` wires factory/user OTP callbacks under `CONFIG_MTD_DATAFLASH_OTP`.
- Dependencies: SPI core, MTD core/partitions, optional DT matching, optional platform `flash_platform_data`, and DataFlash command set semantics.
- Integration role: Adapts chips with nonstandard page/buffer programming into a normal MTD device with partition support and optional OTP exposure.
- Risks/study notes: write path is stateful and page-oriented, with explicit comments acknowledging incomplete error handling and performance optimizations not implemented; erase ignores some per-iteration failures and continues looping; chip page-size mode detection depends on status bit `0x1`, so matching relies on correct power-of-2 vs non-power-of-2 configuration.
