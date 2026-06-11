# Research: sources/bpf-next/drivers/scsi/scsi_logging.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_logging.c`
- Purpose: centralized formatting and printing helpers for SCSI commands, results, sense data, and device-prefixed log messages.
- Important symbols: `sdev_prefix_printk()`, `scmd_printk()`, `__scsi_format_command()`, `scsi_print_command()`, `scsi_print_sense_hdr()`, `__scsi_print_sense()`, `scsi_print_sense()`, and `scsi_print_result()`.
- Dependencies: SCSI debug string helpers like `scsi_opcode_sa_name()`, `scsi_extd_sense_format()`, `scsi_sense_key_string()`, plus `dev_printk()` and request metadata (`disk_name`, request tag).
- Integration role: shared observability layer used by the core queueing path, error handling, ioctl helpers, and debug-facing code to present consistent CDB/sense/result text.
- Risks: temporary buffers are only 128 bytes and allocated with `GFP_ATOMIC`, so logs can truncate or be silently dropped under pressure; long CDBs are handled by multiline printing but still depend on transient buffer allocation.
- Study notes: `__scsi_format_command()` is the reusable formatter also consumed by `scsi_debugfs.c`; `scsi_print_result()` reports the mid-layer disposition plus host byte, which is helpful when correlating with `scsi_decide_disposition()` in `scsi_error.c`.
