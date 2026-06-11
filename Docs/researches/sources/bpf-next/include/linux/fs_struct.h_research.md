# Research: sources/bpf-next/include/linux/fs_struct.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_struct.h`
Purpose: per-task filesystem context (`root`, `pwd`, `umask`) definition and accessors.
Key symbols/config: `struct fs_struct`, lifecycle helpers (`copy_fs_struct`, `free_fs_struct`, `unshare_fs_struct`, `exit_fs`), setters, `get_fs_root()`, `get_fs_pwd()`, `current_chrooted()`, `current_umask()`.
Dependencies/integration: task management, path lookup, chroot/chdir, and fork/unshare logic.
Risks/study notes: root/pwd reads use `read_seqlock_excl()` and immediately `path_get()`, so consumers should note seqlock-based consistency rather than mutex protection. `current_umask()` is a raw access.
