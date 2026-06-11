# Research: sources/bcc/tools/nfsdist.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/nfsdist.py`
- Purpose: histogram of latency for several NFS operations (`read`, `write`, `open`, `getattr`), optionally filtered by PID and scaled to usec/msec.
- Important symbols/config: `start` map stores entry timestamps per TID; `dist_key_t` combines operation name and histogram slot; `trace_return()` is reused by small per-operation wrappers.
- Dependencies/integration: attaches kprobe/kretprobe pairs to `nfs_file_*` and `nfs_getattr`, with optional `nfs4_file_open` support if that symbol exists.
- Risks/study notes: entry timestamp key is only TID, so overlapping NFS operations of different types within one thread can overwrite each other; operation names are fixed short strings copied into the histogram key.
