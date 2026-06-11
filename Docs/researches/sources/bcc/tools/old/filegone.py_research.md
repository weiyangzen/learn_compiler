# Research: sources/bcc/tools/old/filegone.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/filegone.py`
Purpose: traces file disappearance causes, distinguishing delete vs rename. Important symbols: perf event struct `data_t` with `action`, `fname`, `fname2`; version-gated `trace_unlink()` and `trace_rename()` signatures for pre/post Linux 5.12 VFS APIs; user helper `action2str()`. Dependencies/integration: hooks `vfs_unlink`, `vfs_rmdir`, and `vfs_rename`; uses `DNAME_INLINE_LEN`-sized fixed buffers from kernel `dentry->d_name`. Risks/study notes: only base names are emitted, not full paths; rename copies `fname2` using `sizeof(data.fname)` rather than `sizeof(data.fname2)` but sizes match here; filter is compile-time text substitution on PID.
