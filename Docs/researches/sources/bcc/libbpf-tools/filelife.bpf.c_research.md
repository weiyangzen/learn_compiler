# Research: sources/bcc/libbpf-tools/filelife.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filelife.bpf.c`
- Purpose/role: traces short-lived files by recording creation time and reporting lifetime when the file is later unlinked.
- Key points: `start` maps `struct dentry *` to `{ts,cwd_vfsmnt}`, `currevent` carries per-TID unlink context across kprobe/kretprobe, and events are emitted through the `compat.bpf.h` ringbuf/perf abstraction; `probe_create` is reached via `vfs_create`, `vfs_open` with `FMODE_CREATED`, or `security_inode_create`. Risks/study notes: dentry-pointer correlation is opportunistic, full-path reconstruction depends on `path_helpers.bpf.h`, and kernel signature drift for `vfs_create`/`vfs_unlink` is handled via `core_fixes` field probes.
