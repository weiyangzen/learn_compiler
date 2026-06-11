# Research: sources/bcc/tools/nfsslower.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/nfsslower.py`
- Purpose: emits individual NFS operations whose latency exceeds a threshold, covering read/write/open/getattr plus commit operations.
- Important symbols/config: `entryinfo` caches timestamps and file/dentry context, `commitinfo` handles `nfs_commit_*` correlation, and `data_t` perf events encode type, bytes, offset, latency, PID, task, and filename.
- Dependencies/integration: mixes kprobe/kretprobe instrumentation for common file ops with either raw tracepoints or fallback kprobes for NFS commit events; uses a compile flag to silence a kernel-header warning.
- Risks/study notes: filename capture walks kernel structures manually and depends on dentry state; return size uses `PT_REGS_RC(ctx)` cast to `u32`, so negative error codes are not preserved as signed values in output.
