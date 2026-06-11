## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABI XML corpus, apparently the “new” ABI side for a suppression/diff regression test. The visible data models exported ABI from an Android common-mainline Linux kernel build, mostly VFS/filesystem-related translation units, with DWARF-derived declarations encoded as `<abi-instr>`, `<function-decl>`, `<var-decl>`, `<class-decl>`, typedefs, pointer types, arrays, enums, and function pointer types.

Important visible ABI areas:

- `fs/exec.c`: exported process execution helpers such as `install_exec_creds`, `prepare_binprm`, `remove_arg_zero`, `search_binary_handler`, `set_binfmt`.
- `fs/pipe.c`: pipe buffer helpers including `pipe_lock`, `pipe_unlock`, `generic_pipe_buf_*`.
- `fs/namei.c`: path lookup, permission, creation, rename, unlink, symlink, link, mountpoint, and readlink APIs. Notable symbols include `generic_permission`, `inode_permission*`, `kern_path`, `vfs_*`, `lookup_one_len*`, `lock_rename`, `page_symlink_inode_operations`.
- `fs/ioctl.c`: FIEMAP/ioctl ABI plus visible layout for `struct buffer_head`, typedefs `get_block_t`, `bh_end_io_t`.
- `fs/select.c`: poll/select ABI with layouts for `poll_wqueues`, `poll_table_page`, `poll_table_entry`, plus many included networking structs/enums pulled into the ABI graph.
- `fs/dcache.c`: dentry cache globals and functions: `sysctl_vfs_cache_pressure`, `rename_lock`, `empty_name`, `slash_name`, `names_cachep`, `d_alloc`, `d_lookup`, `d_rehash`, `d_splice_alias`, `d_move`, etc.
- `fs/inode.c`: inode lifecycle/reference/hash/time/flag helpers, with visible UAPI `struct fsxattr` layout and callbacks for inode lookup/matching.
- `fs/attr.c`, `bad_inode.c`, `file.c`, `filesystems.c`, `namespace.c`, `seq_file.c`, `xattr.c`, `libfs.c`: exported VFS support surfaces for attributes, fd tables, mount namespace handling, seq_file output helpers, xattrs, and simple/pseudo filesystem helpers.

Dependencies are encoded through `type-id-*` references rather than source includes. The chunk shows cross-instruction reuse of kernel core types such as inode, dentry, file, path, vfsmount, super_block, seq_file, iattr, list/head types, callback typedefs, and several included header-defined structs from `include/linux/*`, `include/uapi/linux/*`, and `include/net/*`.

Integration role: this file is not implementation code; it is ABI fixture data consumed by libabigail tests. Its value is in exact symbol presence, type identity, sizes, layout offsets, parameter lists, return types, source paths, and ELF symbol IDs. Diff tests can compare this “new” ABI against another corpus and verify suppression behavior for PR25128.

Risks/study notes:

- Very high churn risk: tiny source/kernel/debug-info changes can rewrite many `type-id-*` values, line numbers, or reachable type graphs.
- ABI relevance depends on exact struct layout offsets and function signatures; avoid manual edits unless updating expected test data deliberately.
- Some declarations are pulled in indirectly, e.g. networking structs under `fs/select.c`; their presence may reflect debug-info reachability rather than direct filesystem ownership.
- The chunk starts and ends mid-file, so root XML context, test metadata, and later declarations are unavailable here.
