# Research: sources/bcc/libbpf-tools/filetop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filetop.bpf.c`
- Purpose/role: accumulates per-file read/write counts and bytes, keyed by inode/device plus task identity.
- Key points: `entries` maps `struct file_id -> struct file_stat`; `probe_entry` filters by target PID and optionally regular files only, initializes filename/comm/type on first sight, then increments read or write counters from `vfs_read`/`vfs_write` kprobes. Risks/study notes: filename capture uses only the dentry basename, not full path, and key cardinality includes TID/PID so one inode can produce multiple rows.
