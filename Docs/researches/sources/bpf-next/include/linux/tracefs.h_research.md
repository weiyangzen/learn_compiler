# Research: sources/bpf-next/include/linux/tracefs.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tracefs.h`
- Purpose: Tracefs and eventfs file/directory creation API for tracing subsystems.
- Important symbols/configuration: eventfs callback/release typedefs, `struct eventfs_entry`, directory creation/removal helpers, `tracefs_create_file/dir/remove`, instance-directory creation, and `tracefs_initialized()`. Entire API exists only under `CONFIG_TRACING`.
- Dependencies: VFS types, seq_file, internal eventfs inode type.
- Integration role: filesystem-facing control plane for tracing instances, events, and dynamic per-file behavior.
- Risks: `eventfs_callback` runs under internal eventfs locks and explicitly must not re-enter tracefs/eventfs code, or deadlock risk arises; dynamic file creation means file ops/data lifetime must be handled carefully.
- Study notes: eventfs is callback-driven rather than static dentries; that is important for large event trees.
