# Research: sources/bpf-next/drivers/scsi/qedi/qedi_dbg.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_dbg.h`
Purpose: debug/logging API and debugfs support declarations.

Important symbols/configuration:
- Bitmask categories like `QEDI_LOG_INFO`, `QEDI_LOG_CONN`, `QEDI_LOG_SCSI_TM`, `QEDI_LOG_UIO`, `QEDI_TRACK_TID`, `QEDI_LOG_WARN`.
- `struct qedi_dbg_ctx` stores `host_no`, `pdev`, and debugfs dentries.
- Logging macros: `QEDI_ERR`, `QEDI_WARN`, `QEDI_NOTICE`, `QEDI_INFO`.
- Debugfs abstractions: `qedi_list_of_funcs`, `qedi_debugfs_ops`, `qedi_dbg_fileops*`.

Dependencies:
- Includes QED HSI/common headers to support broader driver debugging context.

Integration role:
- Shared contract for all driver logging and per-host debugfs registration.

Risks:
- Very broad bitmask namespace; some bits (`TRACK_*`) imply special runtime assumptions noted in comments.
- Macro-based logging hides format costs unless guarded by mask in callee.

Study notes:
- The category layout is a good map of driver concerns: LL2, connection, TMF, NPIV-style session management, UIO, TID tracking.
