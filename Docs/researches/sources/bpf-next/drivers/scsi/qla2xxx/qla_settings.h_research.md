# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_settings.h

Source group: `group-003266-b8225ab4e91a`
Grouped report: `Docs/researches/groups/group-003266-b8225ab4e91a_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_settings.h`
- Purpose: tiny shared settings header for global driver constants used across the `qla2xxx` code.
- Important symbols:
  - `MAX_RETRIES_OF_ISP_ABORT = 5`: cap for repeated ISP abort attempts.
  - `MAX_LOOP_TIMEOUT = (60 * 5)`: five-minute maximum wait for loop readiness; this value is consumed by wait/recovery logic in `qla_os.c` (`qla2x00_wait_for_hba_online()`, `qla2x00_wait_for_chip_reset()`).
- Dependencies: includes `qla_version.h`, so this header also participates in version/config propagation.
- Integration role: provides timing/retry policy constants used by recovery paths; despite its size, it affects how aggressive or patient the driver is during reset and loop recovery.
- Risks: these constants directly shape timeout behavior. Raising them can delay failure detection and unload; lowering them can make recovery too aggressive on slow fabrics or firmware.
- Study notes: this file is small, but its constants are semantically important because they gate long-running wait loops elsewhere in the driver.
