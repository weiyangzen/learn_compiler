# Research: sources/bcc/tools/old/filelife.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/filelife.py`
Purpose: tracks short-lived files by remembering creation time on `vfs_create` and reporting age on `vfs_unlink`. Important symbols: map `birth` keyed by `struct dentry *`, `trace_create()`, `trace_unlink()`, and text output of `delta` plus `dentry->d_iname`. Dependencies/integration: minimal BCC sample using `bpf_trace_printk` and `trace_fields()`. Risks/study notes: only files deleted after traced creation are reported; `d_iname` captures inline names only and is not a full pathname; pointer-key lifetime assumptions make this more of a heuristic tool.
