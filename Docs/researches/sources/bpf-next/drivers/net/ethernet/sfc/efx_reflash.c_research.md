# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_reflash.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_reflash.c`
- Purpose: firmware update implementation behind devlink flash, including image-format detection, header/CRC validation, NVRAM partition selection, erase/write chunking, and status reporting.
- Key symbols: parsers for three container formats: `efx_reflash_parse_reflash_header()`, `efx_reflash_parse_snic_header()`, `efx_reflash_parse_snic_bundle_header()`; `efx_reflash_parse_firmware_data()` scans the blob for the first valid outer container; `efx_reflash_erase_partition()` and `efx_reflash_write_partition()` chunk operations to respect MCDI limits; `efx_reflash_flash_firmware()` is the top-level devlink entry.
- Dependencies: uses firmware blobs, CRC32, devlink flash status APIs, format constants from `fw_formats.h`, and MCDI NVRAM RPC helpers.
- Integration role: invoked only from devlink flash update, but it depends on NIC capabilities (`BUNDLE_UPDATE`, `flash_auto_partition`, `mcdi_max_ver`) and NVRAM metadata exposed by firmware.
- Risks: parser stops at the first recognizable outer image even if that partition type is unsupported; write alignment and erase alignment rules are strict; failure after `update_start` must still call finish/abort; format support is intentionally narrow (`BOOTROM` and `BUNDLE` for reflash headers).
- Study notes: this file is effectively userspace-facing firmware ABI enforcement. The overflow checks and CRC handling are central; study those before the NVRAM write loop.
