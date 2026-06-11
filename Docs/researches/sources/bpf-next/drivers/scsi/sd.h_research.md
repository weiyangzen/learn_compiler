# Research: sources/bpf-next/drivers/scsi/sd.h

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sd.h`
Purpose: internal header for the SCSI disk driver family, defining shared constants, `struct scsi_disk`, logging helpers, block-size conversion helpers, and zoned/DIF hook declarations.

Important symbols/configuration:
- Timeouts and retry constants: `SD_TIMEOUT`, `SD_MOD_TIMEOUT`, `SD_FLUSH_TIMEOUT_MULTIPLIER`, `SD_WRITE_SAME_TIMEOUT`, `SD_MAX_RETRIES`, `SD_MAX_MEDIUM_TIMEOUTS`.
- Transfer and feature limits: `SD_BUF_SIZE`, `SD_LAST_BUGGY_SECTORS`, `SD_DEF_XFER_BLOCKS`, `SD_MAX_XFER_BLOCKS`, `SD_MAX_WS10_BLOCKS`, `SD_MAX_WS16_BLOCKS`.
- Feature enums:
  - Provisioning modes `SD_LBP_*`.
  - Zeroing modes `SD_ZERO_*`.
- `struct scsi_disk` is the central per-disk state container: device/disk pointers, zoned info, capacities and limits, provisioning/atomic/write-same parameters, runtime booleans/bitfields, and PM/error counters.
- Inline helpers:
  - `scsi_disk(disk)` and `to_scsi_disk(obj)`.
  - `scsi_medium_access_command()` classifies commands relevant for medium-access timeout logic.
  - `logical_to_sectors()`, `logical_to_bytes()`, `bytes_to_logical()`, `sectors_to_logical()` assume sector size is a power of two.

Dependencies:
- Depends on SCSI opcode constants and block layer types.
- Optional zoned functions are either declared or stubbed out behind `CONFIG_BLK_DEV_ZONED`.

Integration role:
- Shared contract across `sd.c`, `sd_dif.c`, and `sd_zbc.c`.
- Logging macros centralize device-name formatting and first-scan-only notices.

Risks:
- Many fields in `struct scsi_disk` are bitfields and small integers; callers rely on them being initialized/reset consistently during probe and revalidate.
- Conversion helpers use `ilog2(sdev->sector_size)` and therefore require validated power-of-two logical block sizes.

Study notes:
- This header is the map for `sd.c`: nearly every state mutation in the driver lands in one of these fields.
- Zoned support is intentionally compiled out cleanly via stubs, so callers can invoke zoned helpers unconditionally.
