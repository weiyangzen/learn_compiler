# Research: sources/bpf-next/sound/soc/sof/ipc3-dtrace.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc3-dtrace.c`
- Purpose: IPC3 DMA trace lifecycle management, debugfs exposure, filter parsing, host buffer synchronization, and suspend/resume/crash handling.
- Important symbols: `struct sof_dtrace_priv`, filter parsers (`trace_filter_parse_*`), `ipc3_trace_update_filter()`, debugfs fops for `filter` and `trace`, trace buffer availability/wait helpers, `ipc3_dtrace_enable/init/release/free`, `ipc3_dtrace_posn_update()`, `ipc3_dtrace_fw_crashed()`, and exported `ipc3_dtrace_ops`.
- Dependencies: SOF IPC3 trace commands, DMA buffer/page-table helpers, debugfs, PM runtime, firmware ABI version checks, and optional DSP-specific trace host callbacks from `ipc3-priv.h`.
- Integration role: backend implementation of `sof_ipc_fw_tracing_ops` for IPC3 devices; it turns firmware DMA trace into a readable debugfs stream and supports runtime trace filter updates.
- Risks: state machine (`DISABLED/STOPPED/INITIALIZING/ENABLED`) drives read semantics; bugs there could hang readers or drop EOF signaling. Filter input is string-parsed and capacity-estimated by delimiter counting. Old/new ABI handling changes command format and stop/free behavior.
- Study notes: trace reads are pull-based from debugfs, but freshness is driven by firmware position updates waking `trace_sleep`.
