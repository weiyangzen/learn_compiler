# Research: sources/bpf-next/fs/vboxsf/super.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/super.c`
Purpose: filesystem registration, mount/reconfigure handling, shared-folder mapping, superblock/inode-cache setup, and module init/exit for `vboxsf`.

- Important symbols: `vboxsf_parse_param()` parses mount options (`nls`, `uid`, `gid`, `ttl`, `dmode`, `fmode`, `dmask`, `fmask`); `vboxsf_fill_super()` maps the host folder and instantiates the root inode/dentry; `vboxsf_setup()` performs one-time host service connection and protocol feature setup; `vboxsf_super_ops` includes `alloc_inode`, `free_inode`, `put_super`, `statfs`.
- Configuration: module parameter `follow_symlinks` flips whether the host resolves symlinks or exposes them; default NLS comes from `CONFIG_NLS_DEFAULT`.
- Dependencies: kernel fs_context API, NLS loading, IDA/IDR allocators, `super_setup_bdi_name()`, and `vboxsf_connect()/map_folder()/set_utf8()/set_symlinks()` wrappers.
- Integration role: owns global module lifecycle and per-mount `vboxsf_sbi`. It bridges mount options and host capabilities into the inode initialization policy used by the rest of the module.
- Risks: setup is global and serialized, while mounts are per-superblock; teardown must respect delayed RCU inode frees. Misconfiguration or old userspace mount helpers are explicitly rejected via `VBSF_MOUNT_SIGNATURE`.
- Study notes: this file shows how the guest first connects to the HGCM service once, then maps individual shared-folder roots per mount.
