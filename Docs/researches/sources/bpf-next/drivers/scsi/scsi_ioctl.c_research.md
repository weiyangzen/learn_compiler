# Research: sources/bpf-next/drivers/scsi/scsi_ioctl.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_ioctl.c`
- Purpose: user-kernel ioctl bridge for SCSI devices, including SG_IO, deprecated `SCSI_IOCTL_SEND_COMMAND`, CD-ROM packet commands, timeout/reserved-size controls, and reset dispatch.
- Important symbols: `scsi_cmd_allowed()` command allowlist; SG_IO path `sg_io()` with `scsi_fill_sghdr_rq()` / `scsi_complete_sghdr_rq()`; deprecated path `sg_scsi_ioctl()`; compatibility marshalling helpers `get_sg_io_hdr()`, `put_sg_io_hdr()`, `scsi_get_cdrom_generic_arg()`, `scsi_put_cdrom_generic_arg()`; top-level `scsi_ioctl()`.
- Dependencies: `scsi_execute_cmd()` from `scsi_lib.c`, `scsi_ioctl_reset()` from `scsi_error.c`, blk-mq request allocation/mapping helpers, compat syscall handling, and user copy APIs.
- Integration role: this is the central dispatch layer for block-device SCSI ioctls, translating user ABI structures into `struct request` / `struct scsi_cmnd` execution.
- Risks: unprivileged access is filtered only by `scsi_cmd_allowed()` and `open_for_write`; deprecated ioctl paths guess CDB length from opcode and cap payloads at `PAGE_SIZE`; SG_IO timeout is user-controlled but clamped to minimum defaults; multiple compat struct conversions create ABI-sensitive code paths.
- Study notes: `scsi_ioctl_block_when_processing_errors()` is the front-door guard against racing normal ioctls with EH, with a special nonblocking exception for `SG_SCSI_RESET`.
