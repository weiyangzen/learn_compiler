# Research: sources/bpf-next/drivers/scsi/sr_vendor.c

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/sr_vendor.c`
- Purpose: handles vendor-specific multisession/XA behavior and legacy blocklength control for SCSI CD-ROM devices.
- Important symbols: vendor IDs `VENDOR_SCSI3`, `VENDOR_NEC`, `VENDOR_TOSHIBA`, `VENDOR_WRITER`, `VENDOR_CYGNAL_85ED`; `sr_vendor_init()` classifies devices and masks unsupported cdrom capabilities; `sr_set_blocklength()` sends `MODE_SELECT`; `sr_cd_check()` detects multisession offsets via vendor-specific or MMC commands and sets `ms_offset`/`xa_flag`.
- Dependencies: `sr.h`, MMC/SCSI constants, BCD conversion, and cdrom constants.
- Integration role: augments generic `sr` behavior with vendor quirks at probe and on media-change revalidation.
- Risks: many paths depend on exact vendor/model string prefixes; vendor-specific command opcodes (`0xde`, `0xc7`) are inherently fragile; command failures can leave multisession disabled via `CDC_MULTI_SESSION` masking.
- Study notes: the Beurer/Cygnal special-case is notable because it disables otherwise normal MMC/audio features to avoid unrecoverable device states.
