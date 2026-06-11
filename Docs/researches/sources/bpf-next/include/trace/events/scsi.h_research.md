# Research: sources/bpf-next/include/trace/events/scsi.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/scsi.h`
- Purpose: traces SCSI command dispatch, dispatch failures, completion/timeout, and error-handler wakeups with strong command/result decoding.
- Important symbols/configuration: large `show_opcode_name`, `show_hostbyte_name`, `show_statusbyte_name`, `show_prot_op_name`, and `show_rtn_name` symbolic tables; `scsi_dispatch_cmd_start/error` and `scsi_cmd_done_timeout_template` capture host/channel/id/lun, tags, SG counts, protection mode, raw CDB bytes, and normalized sense data.
- Dependencies/integration/risk/study notes: depends on `struct scsi_cmnd`, request tags, sense parsing, and a helper `scsi_trace_parse_cdb()` declared but implemented elsewhere. This header is tightly coupled to SCSI midlayer layouts, and the printed result hardcodes `"DRIVER_OK"` / `"COMMAND_COMPLETE"` in the completion template, so interpretation is focused on host/status/sense rather than every result subfield.
