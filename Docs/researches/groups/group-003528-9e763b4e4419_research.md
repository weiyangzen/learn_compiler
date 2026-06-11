## `sources/bpf-next/fs/binfmt_elf_fdpic.c`
- Purpose: Linux `linux_binfmt` loader for ELF FDPIC binaries plus optional ELF core-dump support; registers via `core_initcall(init_elf_fdpic_binfmt)` and fills `elf_fdpic_format` with `.load_binary` and conditional `.core_dump`.
- Key flow: `load_elf_fdpic_binary()` validates ELF/FDPIC, reads program headers via `elf_fdpic_fetch_phdrs()`, resolves `PT_INTERP`, computes stack policy from `PT_GNU_STACK`, calls `begin_new_exec()`, maps executable/interpreter with `elf_fdpic_map_file()`, builds argv/envp/auxv/loadmaps in `create_elf_fdpic_tables()`, then `start_thread()`. Mapping splits by MMU/NOMMU and arrangement flags (`CONSTDISP`, `CONTIGUOUS`, direct `mmap`).
- Integration/risk notes: tightly coupled to `mm_struct`, arch hooks (`elf_fdpic_arch_lay_out_mm`, `ELF_FDPIC_PLAT_INIT`, `ARCH_DLINFO`), and user-copy helpers; ABI-critical fields include `exec_fdpic_loadmap`/`interp_fdpic_loadmap` and auxv entries. Watch cross-config behavior (`CONFIG_MMU`, `CONFIG_ELF_CORE`), dynamic-section validation in `PT_DYNAMIC`, and error unwinding of interpreter/loadmap allocations.

## `sources/bpf-next/fs/binfmt_flat.c`
- Purpose: loader for `bFLT` flat executables, mainly NOMMU-oriented, with optional gzip-compressed payload support (`CONFIG_BINFMT_ZFLAT`) and legacy relocation format support (`CONFIG_BINFMT_FLAT_OLD`).
- Key flow: `load_flat_binary()` sizes the initial stack, calls `load_flat_file()`, updates per-library data pointers, installs arg/env tables with `create_flat_tables()`, and starts execution. `load_flat_file()` parses `struct flat_hdr`, enforces version/size/resource checks, creates mappings, reads or inflates text/data, applies GOT and relocation fixups (`calc_reloc`, `flat_get_addr_from_rp`, `flat_put_addr_at_rp`, `old_reloc`), flushes icache, and zeroes bss/brk/stack space.
- Integration/risk notes: depends on `linux/flat.h`, arch hooks in `asm/flat.h`, `read_code()`, `vm_mmap()`, and NOMMU/MMU branches; `MAX_SHARED_LIBS` is effectively 1 here. Main fragility is relocation correctness and endian/version handling, plus compressed-image paths that copy between kernel/user buffers and rely on header fields staying sane.

## `sources/bpf-next/fs/binfmt_misc.c`
- Purpose: implements `binfmt_misc` binary handler registration/matching plus the pseudo-filesystem interface used to add/remove/enable handlers.
- Key flow: `load_misc_binary()` resolves the active per-userns `binfmt_misc`, finds a `Node` by extension or magic/mask (`search_binfmt_handler`/`get_binfmt_handler`), rewrites argv/interpreter state, optionally opens the target binary/interpreter (`MISC_FMT_OPEN_BINARY`, `MISC_FMT_OPEN_FILE`), and hands execution to the chosen interpreter. Registration parses `:name:type:offset:magic:mask:interpreter:flags` in `create_entry()`.
- Integration/risk notes: concurrency is managed by `entries_lock`, inode locking on the fs root, and `refcount_t users`; namespace behavior comes from lazy `user_ns->binfmt_misc` allocation in `bm_fill_super()`. Study the security-sensitive flags (`P/O/C/F`), `BINPRM_FLAGS_PATH_INACCESSIBLE` handling, and lifetime rules where removal unlinks dentries first and frees `Node` only after outstanding exec lookups drop refs.

## `sources/bpf-next/fs/binfmt_script.c`
- Purpose: minimal `#!` script loader that converts a script exec into an interpreter exec.
- Key flow: `load_script()` verifies `#!`, carefully parses only the first buffered line without assuming full NUL termination, rejects truncated interpreter paths, optionally extracts one interpreter argument, removes old `argv[0]`, pushes script path/interpreter arg/interpreter name into the new argv, updates `bprm->interp`, and opens the interpreter with `open_exec()`.
- Integration/risk notes: depends on generic binfmt helpers (`remove_arg_zero`, `copy_string_kernel`, `bprm_change_interp`) and `BINPRM_FLAGS_PATH_INACCESSIBLE`. The interesting subtlety is the parser: interpreter path must be complete in `bprm->buf`, while interpreter arguments may be truncated because the interpreter can reread the script.

## `sources/bpf-next/fs/bpf_fs_kfuncs.c`
- Purpose: exports filesystem-related BPF kfuncs, primarily for BPF LSM programs, covering task exe-file access, path resolution, and restricted xattr read/write helpers.
- Key flow: `__bpf_kfunc_start_defs()` groups verifier-visible functions such as `bpf_get_task_exe_file`, `bpf_put_file`, `bpf_path_d_path`, `bpf_get_*_xattr`, `bpf_set/remove_dentry_xattr`; xattr helpers route through shared permission checks and `__vfs_*xattr` helpers, with locked and unlocked variants for hooks that do or do not already hold `inode_lock()`.
- Integration/risk notes: verifier metadata is critical here: `BTF_ID_FLAGS` marks acquire/release/sleepable semantics, `bpf_fs_kfuncs_filter()` rejects non-LSM callers, and `d_inode_locked_hooks` selects hooks that must use the locked variants. Security policy is intentionally narrow (`user.*` reads, `security.bpf.*` writes), and post-xattr LSM callbacks are skipped to avoid deadlock recursion.

## `sources/bpf-next/fs/btrfs/Kconfig`
- Purpose: configuration surface for Btrfs core support and selected optional features.
- Key symbols: `BTRFS_FS` pulls in compression, checksum, RAID/XOR, iomap, and page-size dependencies; optional toggles include `BTRFS_FS_POSIX_ACL`, `BTRFS_FS_RUN_SANITY_TESTS`, `BTRFS_DEBUG`, `BTRFS_ASSERT`, and `BTRFS_EXPERIMENTAL`.
- Integration/study notes: this file defines build-time feature gates consumed elsewhere in the tree, including ACL stubs, test object inclusion, debug assertions, and experimental on-disk/runtime behaviors. The help text is also a good map of which features are considered stable vs developer-only.

## `sources/bpf-next/fs/btrfs/Makefile`
- Purpose: build recipe for the Btrfs filesystem object and its optional subcomponents/tests.
- Key configuration: applies aggressive warning flags (`-Wextra`, missing prototypes/declarations, several conditional warnings) and assembles `btrfs-y` from many implementation units, with conditional additions for ACL, debug verification, zoned mode, fs-verity, and sanity tests.
- Integration/study notes: this is the concrete linkage map for the subsystem; it shows which objects are always core (`super.o`, `ctree.o`, `extent-tree.o`, etc.) versus gated by Kconfig. For repo study, it is the fastest way to identify the module boundary and test files compiled into developer builds.

## `sources/bpf-next/fs/btrfs/accessors.c`
- Purpose: implements low-level typed getters/setters for Btrfs on-disk structures stored inside `extent_buffer`s, including support for fields that cross folio boundaries.
- Key symbols: `DEFINE_BTRFS_SETGET_BITS(8/16/32/64)` generates `btrfs_get_*`/`btrfs_set_*`; `report_setget_bounds()` logs invalid member access; `memcpy_split_src()` and the cross-folio branches handle metadata nodes larger than a page; `btrfs_node_key()` reads a node key via `read_eb_member`.
- Integration/risk notes: depends on `extent_io.h`, `fs.h`, `messages.h`, and the pointer-as-offset convention used across Btrfs tree code. This file is ABI-sensitive because it interprets on-disk little-endian layouts directly; the main risks are silent corruption if offsets/lengths are wrong and subtle cross-page cases when `INLINE_EXTENT_BUFFER_PAGES != 1`.

## `sources/bpf-next/fs/btrfs/accessors.h`
- Purpose: large inline accessor layer for Btrfs tree/block/super/item structures, wrapping raw extent-buffer reads/writes and stack copies in consistent endian-aware helpers.
- Key symbols: macro families `read_eb_member`/`write_eb_member`, `BTRFS_SETGET_FUNCS`, `BTRFS_SETGET_HEADER_FUNCS`, `BTRFS_SETGET_STACK_FUNCS`; hundreds of generated accessors for `btrfs_dev_item`, `btrfs_chunk`, items, roots, superblocks, extents, qgroups, etc.; little-endian fast paths for `btrfs_disk_key_*` and key conversion helpers.
- Integration/risk notes: this is the shared ABI glue between in-memory code and `uapi/linux/btrfs_tree.h` layouts, so struct offsets and field sizes are invariants. Study the pointer-as-offset idiom (`btrfs_item_ptr`, `btrfs_node_key_ptr_offset`) and the few helpers with extra invariants such as `WARN_ON(!IS_ALIGNED(...))` in `btrfs_set_device_total_bytes`.

## `sources/bpf-next/fs/btrfs/acl.c`
- Purpose: bridges Btrfs xattr storage with the VFS POSIX ACL API.
- Key flow: `btrfs_get_acl()` maps ACL type to xattr name, fetches raw xattr via `btrfs_getxattr()`, and decodes with `posix_acl_from_xattr()`. `__btrfs_set_acl()` encodes ACLs with `posix_acl_to_xattr()`, uses a NOFS allocation scope while a transaction may be held, writes through `btrfs_setxattr`/`btrfs_setxattr_trans`, and updates the inode ACL cache; `btrfs_set_acl()` also applies `posix_acl_update_mode()`.
- Integration/risk notes: depends on `xattr.c`, transaction handling, and VFS ACL helpers. Edge cases worth studying are `rcu` rejection (`-ECHILD`), default ACLs only on directories, and mode rollback if ACL write fails after `posix_acl_update_mode()` changed `inode->i_mode`.

## `sources/bpf-next/fs/btrfs/acl.h`
- Purpose: public ACL interface for Btrfs with build-time stubs when POSIX ACL support is disabled.
- Key configuration: under `CONFIG_BTRFS_FS_POSIX_ACL` it declares `btrfs_get_acl`, `btrfs_set_acl`, and `__btrfs_set_acl`; otherwise it exports NULL function pointers for VFS hooks and an inline `__btrfs_set_acl()` returning `-EOPNOTSUPP`.
- Integration/study notes: this header is the feature gate consumed by inode/dentry operation tables. The NULL macro pattern is deliberate for VFS hook registration, while the inline fallback preserves internal callsites.

## `sources/bpf-next/fs/btrfs/async-thread.c`
- Purpose: custom Btrfs workqueue wrapper adding adaptive concurrency and ordered completion semantics on top of kernel workqueues.
- Key flow: `btrfs_alloc_workqueue()` / `btrfs_alloc_ordered_workqueue()` create queues; `btrfs_init_work()` initializes `struct btrfs_work`; `btrfs_queue_work()` tracks pending depth and optionally chains ordered work on `ordered_list`; `btrfs_work_helper()` runs the main callback, applies threshold-based tuning, and if needed finalizes ordered callbacks through `run_ordered_work()`.
- Integration/risk notes: synchronization is the core of this file: `pending` + `thresh_exec_hook()` drive `workqueue_set_max_active()`, `WORK_DONE_BIT`/`WORK_ORDER_DONE_BIT` serialize ordered completions, and `smp_mb__before_atomic()` pairs with `smp_rmb()` so ordered callbacks observe prior writes. The `free_self` path is a subtle lifetime defense against work item recycling deadlocks.

## `sources/bpf-next/fs/btrfs/async-thread.h`
- Purpose: interface definition for the Btrfs async work subsystem.
- Key symbols: callback types `btrfs_func_t` and `btrfs_ordered_func_t`, `struct btrfs_work` with embedded `work_struct`, ordered-list link, queue owner pointer, and flags; exported APIs for allocation, queueing, flushing, destruction, and owner/congestion queries.
- Integration/study notes: callers are expected to treat everything below `func`/`ordered_func` in `struct btrfs_work` as internal state. This header defines the contract that `async-thread.c` enforces: normal work may free itself immediately, while ordered work must respect the extra completion/free callback phase.
