# Research: sources/bpf-next/drivers/scsi/scsi_debugfs.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_debugfs.c`
- Purpose: debugfs/`seq_file` formatter for in-flight SCSI requests, exposing command bytes, retry state, timeout age, and command flags.
- Important symbols: `scsi_cmd_flags[]` maps selected `SCMD_*` bits to names; `scsi_flags_show()` prints set bits compactly; `scsi_cmd_list_info()` checks whether a command is on `eh_abort_list` or `eh_cmd_q`; `scsi_show_rq()` is the exported formatter.
- Dependencies: block MQ request private data via `blk_mq_rq_to_pdu()`, command formatting via `__scsi_format_command()`, and SCSI host error-handling lists protected by `shost->host_lock`.
- Integration role: wired into `scsi_lib.c` as blk-mq `.show_rq` under `CONFIG_BLK_DEBUG_FS`, so this is the debug view of the mid-layer request state machine.
- Risks: flag-name lookup assumes `SCMD_*` values remain power-of-two bit positions; list membership is only sampled while formatting; output omits flags without names and falls back to raw bit numbers.
- Study notes: read together with `scsi_error.c` and `scsi_lib.c` to interpret `eh_abort_list`, `eh_cmd_q`, `SCMD_INITIALIZED`, and the lifetime fields printed here.
