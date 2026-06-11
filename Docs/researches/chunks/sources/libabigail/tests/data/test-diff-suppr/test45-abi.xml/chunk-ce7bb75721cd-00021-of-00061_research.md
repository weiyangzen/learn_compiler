## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial libabigail ABI XML corpus. It records 64-bit C ABI declarations grouped by `<abi-instr>` translation-unit paths, mostly Linux kernel filesystem-related objects. Each entry captures exported ELF symbols, source file/line metadata, type IDs, struct/union sizes, member offsets, function parameters, return types, and selected global variables.

Important visible ABI areas:

- `fs/crypto/*`: fscrypt policy and bio APIs such as `fscrypt_ioctl_get_policy_ex`, `fscrypt_decrypt_bio`, `fscrypt_enqueue_decrypt_bio`, and `fscrypt_zeroout_range`.
- `fs/verity/*`: fs-verity enable/measure/open/verify APIs, plus visible layout for `fsverity_info`, `merkle_tree_params`, and `fsverity_hash_alg`.
- `fs/locks.c`: large lock/lease API surface including `locks_alloc_lock`, `posix_lock_file`, `vfs_lock_file`, `generic_setlease`, lease notifier registration, and POSIX lock cleanup.
- `fs/mbcache.c`: `mb_cache` and `mb_cache_entry` layouts, including refcount/list/hash fields and exported cache entry lifecycle/search functions.
- `fs/posix_acl.c`: POSIX ACL cache, allocation, validation, chmod/create/update, xattr conversion, and exported xattr handler globals.
- `fs/iomap/*`: buffered/direct I/O, fiemap, seek, and swapfile activation APIs. Visible callback ABI includes `iomap_ops`, `iomap_page_ops`, and `iomap_dio_ops`.
- `fs/quota/*`: dquot core globals and operations, quota tree format callbacks, quota ID helpers, and `dqstats` layout.
- `fs/proc/*`, `fs/kernfs/*`, `fs/sysfs/*`, `fs/configfs/*`: virtual filesystem registration/removal helpers and object layouts for proc entries, sysctl paths, kernfs/sysfs/configfs attributes/groups/items.
- `fs/jbd2/*`: substantial JBD2 journal ABI: `handle_t`, `transaction_t`, `journal_t`, journal superblock/header layouts, transaction state enum, journaling lifecycle, commit, feature, revoke, metadata access, and inode range functions.
- `fs/fat/*`: FAT directory/inode/file functions and visible on-disk/implementation structs such as `msdos_dir_entry`, `fat_slot_info`, `msdos_sb_info`, and `fat_mount_options`.

Dependencies are represented through `type-id-*` references rather than full local definitions. Many parameter types point to shared kernel abstractions defined elsewhere in the XML, such as inode, file, page, bio, superblock, dentry, kobject, buffer_head, mutex/spinlock/list types, namespace/user types, and block/device identifiers. Some callback types are declared inline as `<function-type>` nodes and then referenced by pointer typedefs.

Integration role: this file is test input for libabigail’s ABI comparison/suppression machinery. The chunk gives the diff engine a dense corpus of exported symbols and layout-sensitive kernel types. It is especially useful for exercising suppression behavior around anonymous structs/unions, bitfields, typedef chains, callback pointer members, global variables, and large interdependent type graphs.

Risks and caveats:

- This is a partial byte range; some referenced `type-id-*` definitions are outside the chunk.
- ABI meaning depends on exact bit sizes and offsets, especially for structs like `journal_s`, `mb_cache_entry`, `msdos_sb_info`, and bitfield-heavy option/state structs.
- Anonymous unions/structs reuse generic names, so identity must come from IDs and source location, not names alone.
- Manual edits are high risk: changing a type ID, size, member offset, ELF symbol ID, or line-associated declaration can alter test expectations.
- The chunk ends mid-declaration in `fs/fat/misc.c`, so the final `fat_mount_options` layout is incomplete here.

Study notes: read each `<abi-instr>` as one source translation unit. Function ABI is primarily in `function-decl` name, `elf-symbol-id`, parameter `type-id`s, and return type. Data-layout ABI is in `class-decl`/`union-decl` `size-in-bits` plus `layout-offset-in-bits`. Callback ABI usually appears as a struct field pointing to a `function-type`.
