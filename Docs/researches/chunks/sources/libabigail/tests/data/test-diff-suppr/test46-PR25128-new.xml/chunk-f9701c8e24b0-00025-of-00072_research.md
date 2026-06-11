## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABI XML fixture, not kernel source itself. It records 64-bit C89 ABI metadata for an Android common kernel build, with `abi-instr` blocks keyed by original source paths. The filename indicates this is the “new” side of a `test-diff-suppr` case, likely consumed by libabigail tests comparing ABI changes under suppression rules.

Important visible configuration and structure:

- XML ABI model uses `type-id-*` references for all types, pointers, qualified types, function types, arrays, structs, unions, enums, variables, and exported functions.
- Each `abi-instr` has `version='1.0'`, `address-size='64'`, and `language='LANG_C89'`.
- The chunk begins mid-definition, so some enclosing type context is unavailable. It ends mid-`crypto_shoot_alg`, so the final function declaration is incomplete in this view.
- Layout data is ABI-critical: `size-in-bits`, `layout-offset-in-bits`, anonymous structs/unions, bitfield-like offsets, and pointer sizes are explicitly encoded.

Visible subsystem coverage:

- FAT/NLS/exportfs:
  - FAT structs include `fat_mount_options` and a larger FAT superblock-like structure with members such as `cluster_size`, `fat_start`, `fat_lock`, `options`, `nls_disk`, `fat_inode`, hash locks/tables, and `rcu`.
  - `nls_table` exposes charset conversion callbacks and module ownership.
  - Exported FAT functions include `__fat_fs_error`, `fat_time_unix2fat`, `fat_truncate_time`, and `fat_update_time`.
  - `exportfs_encode_inode_fh`, `exportfs_encode_fh`, and `exportfs_decode_fh` model file-handle encode/decode ABI.
  - NLS conversion and registry functions include `utf8_to_utf32`, `utf32_to_utf8`, `utf8s_to_utf16s`, `utf16s_to_utf8s`, `__register_nls`, `unregister_nls`, `load_nls`, `unload_nls`, and `load_nls_default`.

- FUSE:
  - Core ABI structs include `fuse_iqueue_ops`, `fuse_iqueue`, `fuse_forget_link`, `fuse_forget_one`, `fuse_arg`, `fuse_args`, `fuse_req`, `fuse_conn`, `fuse_inode`, `fuse_file`, `fuse_io_priv`, `fuse_dev`, `fuse_pqueue`, and `fuse_fs_context`.
  - UAPI-visible protocol structs appear, including `fuse_in_header`, `fuse_out_header`, and `fuse_release_in`.
  - Important exported variables/functions include `fuse_dev_fiq_ops`, `fuse_dev_operations`, `fuse_len_args`, `fuse_get_unique`, `fuse_request_end`, `fuse_simple_background`, `fuse_dequeue_forget`, `fuse_abort_conn`, `fuse_dev_release`, `fuse_do_open`, `fuse_sync_release`, `fuse_direct_io`, `fuse_do_ioctl`, `fuse_file_poll`, `fuse_conn_init`, `fuse_conn_put`, `fuse_conn_get`, `fuse_send_init`, `fuse_free_conn`, and device/superblock helpers.
  - Many FUSE capability flags are encoded as bitfield-style members inside `fuse_conn` and `fuse_args`, making offsets especially important.

- debugfs:
  - `debugfs_automount_t` and helpers for lookup, create, remove, rename, and initialization are modeled.
  - File helpers expose scalar creation APIs such as `debugfs_create_u8/u16/u32/u64`, hex variants, `debugfs_create_bool`, `debugfs_create_blob`, `debugfs_create_regset32`, and `debugfs_create_devm_seqfile`.
  - Structs include `debugfs_blob_wrapper`, `debugfs_reg32`, and `debugfs_regset32`.

- pstore:
  - ABI structs include `pstore_info` with operation callbacks and `pstore_record` with record metadata.
  - Enum `pstore_type_id` lists record categories from `PSTORE_TYPE_DMESG` through `PSTORE_TYPE_MAX`.
  - Exported functions include `pstore_register`, `pstore_unregister`, `pstore_type_to_name`, and `pstore_name_to_type`.

- keys/security:
  - Key-management ABI includes `key_ref_t`, key allocation/update/revocation functions, keyring operations, permission checks, request-key helpers, and user/logon key type variables.
  - Security subsystem ABI includes LSM notifier functions, mount option handling, inode security initialization, xattr/security-context helpers, kernel file-load checks, socket/network hooks, SCTP hooks, TUN hooks, secmark refcount helpers, and `security_locked_down`.
  - Enums include `lsm_event`, `kernel_load_data_id`, and `lockdown_reason`.

- crypto:
  - Visible ABI starts `crypto/api.c`.
  - Structs include `crypto_instance`, `crypto_template`, and `crypto_larval`.
  - Global ABI variables include `crypto_alg_list`, `crypto_alg_sem`, and `crypto_chain`.
  - Exported functions visible before truncation include `crypto_mod_get`, `crypto_mod_put`, `crypto_larval_alloc`, `crypto_larval_kill`, `crypto_probing_notify`, and `crypto_alg_mod_lookup`.

Dependencies and integration role:

- This file depends on libabigail’s XML ABI schema conventions and stable `type-id` graph references across the whole XML document.
- Embedded paths reference Linux kernel headers and source files, but this fixture is a serialized ABI snapshot, not a build input.
- Integration is test-facing: abidiff-style tooling can compare this “new” ABI representation against another XML and apply suppression logic.
- `elf-symbol-id` ties ABI declarations back to exported ELF symbols, making symbol names and function signatures central to test behavior.

Risks and study notes:

- Do not analyze any single `type-id` in isolation unless its definition is visible; many references point outside this chunk.
- Anonymous structs/unions reuse generic names like `__anonymous_struct__`; identity comes from `id` and containing context, not name alone.
- Bit offsets that look surprising, especially repeated low offsets in packed flag regions, are likely intentional ABI layout data.
- Editing this kind of fixture is brittle: changing a struct size, offset, function signature, or `elf-symbol-id` can alter ABI diff expectations even if the XML remains well formed.
- For studying the file, follow `abi-instr path` first, then exported `function-decl`/`var-decl`, then referenced type definitions needed for signatures and layout.
