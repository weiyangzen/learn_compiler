# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_sup.c

Source group: `group-003267-aad0770962c6`
Grouped report: `Docs/researches/groups/group-003267-aad0770962c6_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_sup.c`

Purpose: support layer for QLogic `qla2xxx` adapters covering persistent storage and board-identification paths. The file is split across five main domains visible here: legacy NVRAM serial access (`qla2x00_*nv*`), 24xx+ flash/FLT/FDT discovery (`qla24xx_*`, `qla2xxx_get_flash_info`), option-ROM read/write and version parsing (`*read_optrom*`, `*write_optrom*`, `*get_flash_version`), LED/beacon control (`*beacon*`), and small config readers like VPD / FCP priority / NPIV.

Important symbols and configuration:
- Register access is built around `struct device_reg_2xxx` / `device_reg_24xx`, `rd_reg_*`, `wrt_reg_*`, PIO fallback macros, and many chip-family predicates such as `IS_QLA24XX_TYPE`, `IS_P3P_TYPE`, `IS_QLA28XX`.
- `qla2x00_lock_nvram_access`, `qla2x00_nvram_request`, `qla2x00_write_nvram_word`, `qla2x00_clear_nvram_protection` implement bit-banged serial NVRAM commands with explicit semaphore ownership and polling on `NVR_BUSY` / `NVR_DATA_IN`.
- `qla2xxx_find_flt_start`, `qla2xxx_get_flt_info`, `qla2xxx_get_fdt_info` discover flash layout tables and populate many `ha->flt_region_*` and flash-descriptor fields (`fdt_block_size`, erase/protect commands). These fields become the addressing source for later reads/writes.
- `qla24xx_read_flash_dword` and `qla24xx_write_flash_dword` are the low-level 24xx+ flash primitives; higher layers convert between byte, word, dword, and flash-region offsets.
- Secure-update paths are concentrated in `qla28xx_validate_mcu_signature`, `qla28xx_extract_sfub_and_verify`, and `qla28xx_write_flash_data`, which add secure-region checks, SFUB verification, FAC semaphore handling, and possible reset-to-ROM flow.
- `qla2xxx_flash_npiv_conf`, `qla2xxx_get_vpd_field`, and `qla24xx_read_fcp_prio_cfg` are consumers of flash-resident config formats and translate them into runtime state or FC transport objects.

Dependencies and integration role:
- Depends directly on `qla_def.h` for hardware structs, flags, register bits, adapter-family tests, and `isp_ops`.
- Uses Linux kernel services: delays (`udelay`, `msleep`), scheduling points (`cond_resched`), DMA allocation, `kmalloc`/`vmalloc`, PCI config access, spinlocks, and SCSI request blocking.
- Integrates with broader driver state through `struct qla_hw_data` and `scsi_qla_host_t`: it mutates flash-region offsets, firmware/VPD version fields, beacon state, secure-flash flags, and mailbox/DPC flags. Flash/optrom updates explicitly suspend request flow and coordinate with DPC reset/restart paths.
- FC transport integration is visible in NPIV provisioning via `fc_vport_create`.

Risks and sharp edges visible in this file:
- Heavy reliance on magic constants, chip-ID branches, and command sequences makes behavior fragile across new hardware variants.
- Many paths are polling loops with large timeouts and mixed `udelay`/`cond_resched`; failures can be slow and recovery is often only logged.
- Endianness handling is pervasive and easy to get wrong; some paths store little-endian in buffers while others read big-endian firmware metadata.
- Scratch-buffer reuse through `req->ring` and type-punning casts assumes strong caller-side serialization.
- `qla2x00_read_optrom_data` loops `for (addr = offset; addr < length; ...)`, which reads `length - offset` bytes when `offset != 0`; that looks like an offset/length bug or at minimum a contract that deserves verification.
- `qla25xx_write_nvram_data` does full 64 KiB read-modify-write of the VPD/NVRAM flash region, so partial updates still rewrite the whole region.
- Secure-flash update flow in `qla28xx_write_flash_data` is complex: semaphore ownership, write-protect toggling, ROM reset, and secure mailbox sequencing create multiple failure windows.
- `qla28xx_extract_sfub_and_verify` has an unused `len` parameter, suggesting API drift.

Study notes:
- Read this file by family: legacy `qla2x00` register-bitbang paths first, then 24xx+ FLT/FDT discovery, then secure 28xx update handling.
- Track address units carefully: some helpers take bytes, others words or dwords, and many conversions are `<< 2` / `>> 2`.
- The most important runtime outputs are the populated `ha->flt_region_*` addresses and flash descriptor fields; nearly every later flash/NVRAM feature depends on those being correct.
- For behavioral review, the highest-value call chains are `qla2xxx_get_flash_info`, `qla24xx_write_optrom_data`/`qla28xx_write_flash_data`, and the suspend/resume helpers around optrom access.
