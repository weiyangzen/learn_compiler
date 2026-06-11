# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.h

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.h`
- Purpose: public constants and prototypes for the shared-data/flash support code.
- Important symbols: flash method enum, manufacturer/device IDs, DQ status-bit masks, erase/write timing constants, sector geometry, error/status codes (`FAIL_*`, `FLASH_OK`), and firmware image metadata structs (`controller_id`, `image_info`, `bios_file_header`).
- Dependencies: expects `struct asd_ha_struct` from the main driver headers; consumers are the flash/OCM implementation and any firmware-update path.
- Integration role: ABI-like contract for flash identification and update helpers, plus on-disk BIOS image header layout.
- Risks: error codes are driver-private integers, not standard `-errno`; packed file header fields imply strict layout coupling to external image producers.
- Study notes: this header is mostly protocol/constants; the interesting behavior lives in `aic94xx_sds.c`.
