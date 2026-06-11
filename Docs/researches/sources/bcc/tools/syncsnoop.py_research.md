# Research: sources/bcc/tools/syncsnoop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/syncsnoop.py`
- Purpose: traces sync-related syscalls and prints time, comm, and syscall name.
- Important symbols: enum `sync_syscalls`, helper `__syscall()`, perf `events`, `sys_names` tuple used for userland decoding.
- Dependencies/config: raw BCC `attach_kprobe` calls against syscall fnnames for `sync`, `fsync`, `fdatasync`, `msync`, `sync_file_range`, and `syncfs`; `printb` for mixed bytes/text output.
- Integration role: basic “which process is syncing” syscall tracer spanning several related APIs.
- Risks/study notes: no existence checks before attaching syscall probes, unlike some other scripts; `EventType` class members are tuples due to trailing commas but the class is unused.
