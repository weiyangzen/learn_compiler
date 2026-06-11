# Research: sources/bpf-next/drivers/scsi/qedi/qedi_debugfs.c

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_debugfs.c`
Purpose: debugfs implementation for per-host inspection and a recovery-control toggle.

Important symbols/configuration:
- Global `qedi_do_not_recover` kill switch.
- Tree lifecycle: `qedi_dbg_init`, `qedi_dbg_exit`, `qedi_dbg_host_init`, `qedi_dbg_host_exit`.
- Exposed files: `gbl_ctx`, `do_not_recover`, `io_trace`.
- Seqfile handlers dump CQ/status block state and the rolling I/O trace buffer.

Dependencies:
- Built only under `CONFIG_DEBUG_FS`.
- Consumes `qedi_ctx`, fastpath/queue state, and log buffer from core driver state.

Integration role:
- Operational introspection layer. `do_not_recover` is consulted by TMF abort logic in `qedi_fw.c`, so this file is not purely observational.

Risks:
- `qedi_dbg_do_not_recover_cmd_write()` uses `strncmp` directly against a `__user` buffer without copying it into kernel memory first; that is a notable correctness/safety smell in visible code.
- Debugfs toggles can materially alter recovery behavior.

Study notes:
- `gbl_ctx` is useful for understanding queue producer/consumer divergence during completion debugging.
- `io_trace` mirrors fields from `struct qedi_io_log` in circular order starting at `io_trace_idx`.
