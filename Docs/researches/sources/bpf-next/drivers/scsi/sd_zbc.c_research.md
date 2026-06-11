# Research: sources/bpf-next/drivers/scsi/sd_zbc.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sd_zbc.c`
Purpose: implements SCSI Zoned Block Commands support for `sd`, including REPORT ZONES parsing, zone-management request setup, zoned capability validation, and queue/zoned-disk metadata configuration.

Important symbols/configuration:
- `sd_zbc_do_report_zones()` issues `ZBC_IN / REPORT ZONES`.
- `sd_zbc_report_zones()` is the block-layer callback that iterates zones and emits `blk_zone` records through `disk_report_zone()`.
- `sd_zbc_setup_zone_mgmt_cmnd()` prepares `ZBC_OUT` commands for reset/open/close/finish.
- `sd_zbc_complete()` quiets benign `ILLEGAL_REQUEST/ASC 0x24` failures on conventional zones.
- Validation helpers:
  - `sd_zbc_check_zoned_characteristics()` parses VPD page `0xb6`, enforces unconstrained reads, and handles constant zone start offset granularity.
  - `sd_zbc_check_capacity()` cross-checks READ CAPACITY vs REPORT ZONES and extracts zone size.
  - `sd_zbc_read_zones()` configures queue zoned limits before gendisk capacity is set.
  - `sd_zbc_revalidate_zones()` refreshes kernel zone metadata after capacity is known.

Dependencies:
- SCSI ZBC opcodes and VPD pages.
- Block zoned APIs (`blk_revalidate_disk_zones`, `disk_report_zone`, queue zoned flags/limits).
- `sd_trace.h` generates tracepoints for related zoned events.

Integration role:
- Called from `sd_init_command()` for zone-management request ops.
- Called from `sd_done()` for zoned completion post-processing.
- Revalidation hooks are invoked from `sd_revalidate_disk()` both before and after `set_capacity_and_notify()`.

Risks:
- Strict validation: non-power-of-two zone sizes, unsupported constrained-read devices, invalid zone-alignment methods, malformed REPORT ZONES replies, and gap zones without constant offsets all hard-fail support.
- Buffer sizing in `sd_zbc_alloc_report_buffer()` is constrained by queue max sectors, max segments, and inline bio vectors because REPORT ZONES cannot be split.
- `sd_zbc_report_zones()` carefully checks monotonic LBA progression and overflow (`start_lba + zone_length < start_lba`); this is parser hardening against bad devices.

Study notes:
- There are two zoned-info phases in `struct scsi_disk`: `early_zone_info` before capacity publication, `zone_info` after block-layer zone revalidation.
- Host-managed ZBC devices force 16-byte RW/SYNC commands and physical-block write granularity.
