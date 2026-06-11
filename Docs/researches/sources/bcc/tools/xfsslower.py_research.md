# Research: sources/bcc/tools/xfsslower.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/xfsslower.py`
Purpose: emit detailed events for XFS operations slower than a configurable threshold rather than aggregated histograms. Important symbols: `entryinfo` keyed by `{id,type}` to permit concurrent op types per thread, `val_t` with timestamp/file/offset, `data_t` perf payload, entry handlers for read/write/open/fsync, shared `trace_return(type)`, and threshold/PID substitutions via `FILTER_US` and `FILTER_PID`. Dependencies/integration: BCC perf buffers, XFS `xfs_file_*` kprobe/kretprobe pairs, `struct qstr`/dentry reads for filename extraction, and optional CSV formatting in Python. Risks/study notes: `PT_REGS_RC(ctx)` is used as `size` for all operations even though non-read/write returns are not byte counts, file names are limited by `DNAME_INLINE_LEN`, and the code contains a workaround for backward time deltas from historical issue `#728`.
