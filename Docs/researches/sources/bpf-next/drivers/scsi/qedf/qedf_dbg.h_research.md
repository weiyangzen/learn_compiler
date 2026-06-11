# Research: sources/bpf-next/drivers/scsi/qedf/qedf_dbg.h

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_dbg.h`
Declares debug/logging interfaces, debug masks, debugfs/sysfs support structs, and optional debugfs entry helpers.

- Important symbols: log-mask bitfield definitions (`QEDF_LOG_*`), `struct qedf_dbg_ctx`, `QEDF_ERR/WARN/NOTICE/INFO` macros, `struct sysfs_bin_attrs`, `struct qedf_debugfs_ops`, and debugfs file-op macros `qedf_dbg_fileops` / `_seq`.
- Dependencies: kernel core headers, PCI, SCSI transport, filesystem types, and QED common interfaces.
- Integration role: central header for all driver logging/debug plumbing. `qedf_dbg_ctx` is embedded in `struct qedf_ctx`, which lets any subsystem log with host/device context.
- Risks: `QEDF_TRACK_CMD_LIST` overlaps `QEDF_TRACK_TID` range semantically and relies on comments rather than strong typing; debug masks are plain integers with no compile-time guardrails.
- Study notes: this file is a map for what debug surfaces exist even when implementations are elsewhere; pairing it with `qedf_debugfs.c` clarifies the operator-facing diagnostics.
