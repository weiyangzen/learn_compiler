# Research: sources/bpf-next/drivers/scsi/scsi_logging.h

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_logging.h`
- Purpose: defines the SCSI midlayer debug/logging bitfield layout and the macros used throughout drivers/scsi to gate logging code at compile time and runtime.
- Important symbols: `scsi_logging_level` is a 32-bit word split into ten 3-bit fields (`SCSI_LOG_*_SHIFT`, `SCSI_LOG_*_BITS`) for areas like error recovery, timeout, scan, queueing, completion, and ioctl.
- Configuration behavior: under `CONFIG_SCSI_LOGGING`, `SCSI_LOG_LEVEL()` extracts a field and `SCSI_CHECK_LOGGING()` runs `CMD` only if the configured level is greater than the requested threshold; otherwise all helpers collapse to no-ops.
- Integration role: higher-level macros such as `SCSI_LOG_SCAN_BUS()` and `SCSI_LOG_MLQUEUE()` are the stable interface used elsewhere, so callers do not manipulate the global bitfield directly.
- Risks/study notes: the comparison is `configured > LEVEL`, not `>=`, so level semantics are slightly non-obvious; `CMD` is statement-like and may contain side effects, but the do/while wrappers keep macro expansion safe.
