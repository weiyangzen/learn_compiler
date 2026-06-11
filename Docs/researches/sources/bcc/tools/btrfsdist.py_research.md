# Research: sources/bcc/tools/btrfsdist.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/btrfsdist.py`
Purpose: latency histogram for btrfs read/write/open/fsync operations, optionally PID-filtered and scaled to us/ms.
Important symbols/config: BPF `start` map keyed by TID and `dist` histogram keyed by operation name plus log2 latency bucket; `BTRFS_FILE_OPERATIONS` is resolved from `/proc/kallsyms` and injected; reads/opens use generic VFS hooks with `f_op` filtering.
Dependencies/integration: attaches kprobe/kretprobe pairs to `generic_file_read_iter`, `btrfs_file_write_iter`, `generic_file_open`, and `btrfs_sync_file`; depends on `CONFIG_KALLSYMS_ALL` for symbol resolution.
Risks/study notes: hard-codes older btrfs/VFS call paths; missing `start` entries are silently ignored; per-TID state means nested traced ops on one thread could overwrite timestamps.
