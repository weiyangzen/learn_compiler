# Research: sources/bpf-next/drivers/scsi/qedi/qedi_dbg.c

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_dbg.c`
Purpose: logging backend for QEDI debug macros.

Important symbols/configuration:
- Exported log functions: `qedi_dbg_err`, `qedi_dbg_warn`, `qedi_dbg_notice`, `qedi_dbg_info`.
- Uses global mask `qedi_dbg_log` to gate all but error logs.
- Log format includes PCI device name, function, line, and host number when context exists.

Dependencies:
- Depends on `qedi_dbg_ctx` from `qedi_dbg.h` and kernel `pr_*` logging.

Integration role:
- Provides uniform low-overhead debug output across the driver; most call sites use macros from `qedi_dbg.h`.

Risks:
- Warn/notice/info logging is mask-controlled, so missing mask configuration can hide important diagnostics.
- No rate limiting here; callers must avoid hot-path spam.

Study notes:
- Error logs always print; the rest are selectively enabled by category bitmask.
