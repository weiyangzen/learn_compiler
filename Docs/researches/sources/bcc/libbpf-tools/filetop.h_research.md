# Research: sources/bcc/libbpf-tools/filetop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filetop.h`
- Purpose/role: shared key/value ABI for per-file statistics.
- Key points: `struct file_id` combines inode/dev/rdev with PID/TID; `struct file_stat` carries counts, byte totals, cached basename, comm, and a one-byte type marker. Study note: `PATH_MAX` here is only for the stored basename/path field size, not evidence of full-path capture.
