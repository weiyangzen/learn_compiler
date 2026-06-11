# Research: sources/bpf-next/fs/autofs/inode.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/autofs/inode.c`
- Purpose: autofs superblock/inode lifecycle and mount-parameter plumbing for the new `fs_context` API.
- Key symbols: `autofs_new_ino()/clean_ino()/free_ino()`, `autofs_kill_sb()`, `autofs_show_options()`, `autofs_param_specs`, `autofs_parse_param()`, `autofs_alloc_sbi()`, `autofs_validate_protocol()`, `autofs_fill_super()`, `autofs_get_inode()`.
- Dependencies/integration: depends on `autofs_i.h` types/ops (`autofs_sb_info`, `autofs_info`, dentry/inode/file ops, pipe validation helpers, type flag helpers); installs `autofs_sops`; ties mount options like `fd`, `uid/gid`, `pgrp`, protocol versions, and indirect/direct/offset mode into `sbi`.
- Risks/study notes: mixed lifetime models are deliberate (`kfree_rcu` after live mount, plain `kfree` in `autofs_free_fc()` before publication); `autofs_fill_super()` has several early-return paths around root creation and process-group lookup worth tracing for cleanup correctness.
