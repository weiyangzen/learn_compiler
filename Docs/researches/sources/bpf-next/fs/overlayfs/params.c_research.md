# Research: sources/bpf-next/fs/overlayfs/params.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/params.c`
Purpose: mount parameter definition, parsing, normalization, validation, fs_context lifecycle, and mount-option rendering for overlayfs.

- Important symbols/configuration:
  - Module parameters define global defaults: `redirect_dir`, `redirect_always_follow`, `xino_auto`, `index`, `nfs_export`, `metacopy`.
  - `ovl_parameter_spec[]` declares supported fsopen/mount parameters including `lowerdir`, `lowerdir+`, `datadir+`, `upperdir`, `workdir`, `redirect_dir`, `index`, `uuid`, `nfs_export`, `xino`, `metacopy`, `verity`, `fsync`, `volatile`, `override_creds`.
  - `ovl_parse_param_split_lowerdirs()` implements lowerdir syntax with `:` for merged lowers and `::` transitions to data-only layers.
  - `ovl_mount_dir_check()` enforces directory-ness, casefold consistency, upper writability, stack ordering, and maximum depth.
  - `ovl_fs_params_verify()` resolves feature dependencies/conflicts:
    - `metacopy` requires redirect-on.
    - `nfs_export` depends on `index` and conflicts with `metacopy`/`verity`.
    - `userxattr` disables redirect/metacopy defaults.
    - trusted-xattr-requiring features need `CAP_SYS_ADMIN` unless `userxattr`.
  - `ovl_show_options()` reconstructs effective mount options.
- Dependencies:
  - Uses `fs_context`, `fs_parser`, VFS path lookup, and overlay helpers like `ovl_dentry_casefolded()`, `ovl_dentry_weird()`, `ovl_force_readonly()`, `ovl_should_sync()`.
  - Cooperates with `super.c` via `ovl_fill_super()` and `ovl_free_fs()`.
- Integration role:
  - This file is the policy front door for overlayfs mounts. It shapes `struct ovl_config` before `super.c` consumes it and preserves user-visible mount option reporting.
- Risks:
  - Lowerdir parsing is tricky; escaped colons and `::` semantics are easy to mis-handle.
  - Several defaults are function-returning helpers, but `ovl_init_fs_context()` assigns `ofs->config.index = ovl_index_def;` and `nfs_export = ovl_nfs_export_def;` without calling them; that stands out as worth verifying in context.
  - Option conflict resolution sometimes silently downgrades features, which can surprise callers.
- Study notes:
  - Read `ovl_parse_param()` and `ovl_fs_params_verify()` together; parsing and validation are intentionally split.
  - The distinction between legacy `lowerdir=` and incremental `lowerdir+/datadir+` is important for show-options and ordering rules.
  - `override_creds` is security-relevant: it swaps the stored creator creds used later by `with_ovl_creds`.
