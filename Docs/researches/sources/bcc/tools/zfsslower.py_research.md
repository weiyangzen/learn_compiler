# Research: sources/bcc/tools/zfsslower.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/zfsslower.py`
Purpose: ZFS analogue of `xfsslower`, printing slow operation events with per-event details. Important symbols: `entryinfo` keyed only by `u64 id`, `val_t`, `data_t`, `trace_rw_entry`, `trace_open_entry`, `trace_fsync_entry`, shared `trace_return(type)`, and the same symbol-family selection logic across `zpl_iter_*`, `zpl_aio_*`, and `zpl_*`. Dependencies/integration: BCC perf buffers, ZFS ZPL dynamic probes, dentry/qstr filename extraction, and Python CSV/human-readable output. Risks/study notes: unlike `xfsslower`, the map key omits operation type, so concurrent traced ZFS ops on the same thread can overwrite each other; this is the main structural difference to study.
