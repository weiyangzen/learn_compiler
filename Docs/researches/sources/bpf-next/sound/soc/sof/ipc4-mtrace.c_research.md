# Research: sources/bpf-next/sound/soc/sof/ipc4-mtrace.c

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-mtrace.c`
- Purpose: implements IPC4 firmware log tracing (“mtrace”) over debug slots and exposes per-core log streams plus runtime logging controls via debugfs.
- Important symbols: `sof_mtrace_priv`/`sof_mtrace_core_data` hold global and per-core state; `ipc4_mtrace_enable()` programs system time and log enable state; `sof_mtrace_find_core_slots()` maps debug slot descriptors to cores; `sof_ipc4_mtrace_update_pos()` refreshes DSP write pointers; debugfs file ops stream `[avail][payload]` chunks from shared slots.
- Dependencies/configuration: depends on debugfs, mailbox read/write helpers, FW config values (`mtrace_log_bytes`, `mtrace_type`), IPC4 FW param IDs, waitqueues/mutexes, and debug slot constants/macros.
- Integration role: plugs into `ipc4_mtrace_ops` for init/free/suspend/resume/crash handling and provides the observable FW trace path for diagnostics.
- Risks and study notes: read path is ring-buffer sensitive and assumes 4-byte alignment of DSP write pointer; `slot_offset` may arrive late, handled via `delayed_pos_update`; only one opener per core file is allowed; if tracing init fails the code intentionally degrades without blocking audio.
