## `sources/bpf-next/fs/autofs/inode.c`
- Purpose: autofs superblock/inode lifecycle and mount-parameter plumbing for the new `fs_context` API.
- Key symbols: `autofs_new_ino()/clean_ino()/free_ino()`, `autofs_kill_sb()`, `autofs_show_options()`, `autofs_param_specs`, `autofs_parse_param()`, `autofs_alloc_sbi()`, `autofs_validate_protocol()`, `autofs_fill_super()`, `autofs_get_inode()`.
- Dependencies/integration: depends on `autofs_i.h` types/ops (`autofs_sb_info`, `autofs_info`, dentry/inode/file ops, pipe validation helpers, type flag helpers); installs `autofs_sops`; ties mount options like `fd`, `uid/gid`, `pgrp`, protocol versions, and indirect/direct/offset mode into `sbi`.
- Risks/study notes: mixed lifetime models are deliberate (`kfree_rcu` after live mount, plain `kfree` in `autofs_free_fc()` before publication); `autofs_fill_super()` has several early-return paths around root creation and process-group lookup worth tracing for cleanup correctness.

## `sources/bpf-next/fs/autofs/root.c`
- Purpose: autofs directory, dentry, automount-trigger, and ioctl control-plane behavior.
- Key symbols: `autofs_root_operations`, `autofs_dir_operations`, `autofs_dir_inode_operations`, `autofs_dentry_operations`, `autofs_d_automount()`, `autofs_d_manage()`, `autofs_lookup()`, `autofs_root_ioctl_unlocked()`, `AUTOFS_IOC_*` handling.
- Dependencies/integration: coordinates with wait/expire code (`autofs_wait`, `autofs_expire_*`), daemon mode checks (`autofs_oz_mode()`), active/expiring dentry lists in `sbi`, and VFS managed dentry flags for automount traps.
- Risks/study notes: concurrency is the main complexity: `lookup_lock`, `fs_lock`, unhashed dentry replacement, and rootless multi-mount cases; unlink/rmdir intentionally avoid normal negative-dentry semantics and instead route through expiring lists, which is easy to misread during debugging.

## `sources/bpf-next/fs/autofs/symlink.c`
- Purpose: minimal symlink inode operations for autofs.
- Key symbols: `autofs_get_link()`, `autofs_symlink_inode_operations`.
- Dependencies/integration: uses `autofs_sbi()`/`autofs_dentry_ino()` to refresh `last_used` for non-daemon accesses; link payload is stored in `inode->i_private` and returned directly.
- Risks/study notes: `!dentry` returns `-ECHILD`, matching RCU/pathwalk expectations; no delayed cleanup is registered because the symlink target buffer lifetime is inode-owned and freed in inode eviction.

## `sources/bpf-next/fs/autofs/waitq.c`
- Purpose: daemon request queueing, notification, and completion for autofs mount/expire events.
- Key symbols: `autofs_catatonic_mode()`, `autofs_write()`, `autofs_notify_daemon()`, `autofs_wait()`, `autofs_wait_release()`, `validate_request()`, static `autofs_next_wait_queue`.
- Dependencies/integration: serializes through `sbi->wq_mutex` and `pipe_mutex`, writes protocol v4/v5 packets to the daemon pipe, and interacts with per-dentry state flags like `AUTOFS_INF_PENDING`/`EXPIRING`.
- Risks/study notes: careful lifetime handling around `wq->wait_ctr`, `wq->name.name`, and mutex drop/reacquire paths is central; failure on daemon pipe write can force catatonic mode, so pipe correctness is a single-point failure.

## `sources/bpf-next/fs/backing-file.c`
- Purpose: shared helpers for stackable filesystems to open and operate on “backing” files under alternate creds while preserving the user-visible path.
- Key symbols: `backing_file_open()`, `backing_tmpfile_open()`, `backing_file_read_iter()/write_iter()`, `backing_file_splice_read()/splice_write()`, `backing_file_mmap()`, `struct backing_aio`, `backing_aio_*`, `backing_aio_cachep`.
- Dependencies/integration: depends on `alloc_empty_backing_file()`, `backing_file_set_user_path()`, VFS read/write/splice/mmap helpers, credential scoping via `scoped_with_creds`, and DIO completion workqueues from `super_block`.
- Risks/study notes: async I/O path is the interesting part: cloned `kiocb`, refcounted wrapper object, and deferred completion to `s_dio_done_wq` for serialized metadata updates; callers must supply a valid `backing_file_ctx` with callbacks that tolerate completion from workqueue context.

## `sources/bpf-next/fs/bad_inode.c`
- Purpose: canonical “bad inode” fallback that turns all operations into `-EIO`.
- Key symbols: `bad_inode_ops`, `bad_file_ops`, `make_bad_inode()`, `is_bad_inode()`, `iget_failed()`.
- Dependencies/integration: used by filesystems when inode read/initialization fails; plugs into generic inode lifetime and export logic through `i_op`/`i_fop`.
- Risks/study notes: intentionally coarse-grained; `make_bad_inode()` resets mode/timestamps and clears xattr capability flags, so it is a terminal state rather than a recoverable marker.

## `sources/bpf-next/fs/befs/Kconfig`
- Purpose: build-time configuration for the BeFS driver.
- Key symbols/config: `CONFIG_BEFS_FS` enables read-only BeFS support; `CONFIG_BEFS_DEBUG` adds `-DDEBUG`-gated debug output and mount-time `debug` option handling.
- Dependencies/integration: requires `BLOCK`, selects `BUFFER_HEAD` and `NLS`.
- Risks/study notes: help text is explicit that Linux exposes only a subset of BeFS features and that the driver is read-only.

## `sources/bpf-next/fs/befs/Makefile`
- Purpose: object composition for the BeFS module.
- Key symbols/config: `obj-$(CONFIG_BEFS_FS) += befs.o`, `befs-objs := datastream.o btree.o super.o inode.o debug.o io.o linuxvfs.o`, `ccflags-$(CONFIG_BEFS_DEBUG) += -DDEBUG`.
- Dependencies/integration: `linuxvfs.o` is the VFS-facing entrypoint; other objects split schema, I/O, block mapping, and tree lookup support.
- Risks/study notes: debug behavior depends on both Kconfig and code-level `#ifdef CONFIG_BEFS_DEBUG`, not just `-DDEBUG`.

## `sources/bpf-next/fs/befs/befs.h`
- Purpose: core in-memory BeFS driver types, public helpers, and debug function declarations.
- Key symbols: `struct befs_mount_options`, `struct befs_sb_info`, `struct befs_inode_info`, `enum befs_err`, `BEFS_SB()`, `BEFS_I()`, `iaddr2blockno()`, `blockno2iaddr()`, `befs_iaddrs_per_block()`.
- Dependencies/integration: includes on-disk schema from `befs_fs_types.h` and conversion helpers via trailing `#include "endian.h"`; all driver C files use these accessors.
- Risks/study notes: `befs_inode_info` stores either a decoded datastream or inline symlink data; `struct befs_sb_info` combines decoded superblock fields with Linux mount/NLS state, so callers must distinguish on-disk facts from mount-policy overrides.

## `sources/bpf-next/fs/befs/befs_fs_types.h`
- Purpose: packed on-disk BeFS schema and constants.
- Key symbols: filesystem magic/cleanliness constants, inode flags, `befs_super_block`, `befs_inode`, `befs_disk_data_stream`, `befs_disk_block_run`, `befs_disk_btree_super`, `befs_btree_nodehead`, `BEFS_NAME_LEN`, `BEFS_SYMLINK_LEN`, `BEFS_DBLINDIR_BRUN_LEN`.
- Dependencies/integration: consumed by endian conversion code, inode/super validation, datastream mapping, and B+tree traversal.
- Risks/study notes: all disk structs are `PACKED`; the split between `fs16/fs32/fs64` disk types and host-side structs is central to correctness, especially on mixed-endian images.

## `sources/bpf-next/fs/befs/btree.c`
- Purpose: read-only BeFS B+tree traversal for directory/index lookup.
- Key symbols: `befs_btree_find()`, `befs_btree_read()`, `befs_bt_read_super()`, `befs_bt_read_node()`, `befs_btree_seekleaf()`, `befs_find_key()`, `befs_bt_get_key()`, `befs_compare_strings()`.
- Dependencies/integration: layered on `datastream.c` and buffer-head I/O; consumes decoded `befs_data_stream` and BeFS endian helpers; `linuxvfs.c` uses it for directory lookup and readdir.
- Risks/study notes: implementation only supports string-keyed directory-style trees; boundary math around packed keys/value arrays is worth close review, especially `befs_bt_get_key()` index checks and overflow-node traversal.

## `sources/bpf-next/fs/befs/btree.h`
- Purpose: public prototypes for BeFS tree lookup/traversal.
- Key symbols: `befs_btree_find()`, `befs_btree_read()`.
- Dependencies/integration: included by `linuxvfs.c`; hides internal node layout/manipulation details from the VFS layer.
- Risks/study notes: interface is intentionally read-only and string/directory oriented.

## `sources/bpf-next/fs/befs/datastream.c`
- Purpose: map BeFS file logical offsets to disk block runs and read datastream-backed content.
- Key symbols: `befs_read_datastream()`, `befs_fblock2brun()`, `befs_read_lsymlink()`, `befs_count_blocks()`, `befs_find_brun_direct()/indirect()/dblindirect()`, `BAD_IADDR`.
- Dependencies/integration: uses `io.c` block reads, `befs_sb_info` geometry (`block_shift`, AG layout), and endian conversion helpers; powers regular-file reads, long symlinks, and B+tree node reads.
- Risks/study notes: direct and indirect mapping are straightforward; double-indirect math is the most fragile area and should be studied carefully for index arithmetic and bounds handling.

## `sources/bpf-next/fs/befs/datastream.h`
- Purpose: public datastream API.
- Key symbols: prototypes for `befs_read_datastream`, `befs_fblock2brun`, `befs_read_lsymlink`, `befs_count_blocks`, plus `BAD_IADDR`.
- Dependencies/integration: shared by `btree.c` and `linuxvfs.c`.
- Risks/study notes: interface assumes caller already has host-decoded `befs_data_stream`.

## `sources/bpf-next/fs/befs/debug.c`
- Purpose: BeFS logging and optional structure dump utilities.
- Key symbols: `befs_error()`, `befs_warning()`, `befs_debug()`, `befs_dump_inode()`, `befs_dump_super_block()`, `befs_dump_index_entry()`, `befs_dump_index_node()`.
- Dependencies/integration: depends on `CONFIG_BEFS_DEBUG` for verbose dumps; called throughout mount, inode decode, and B+tree code.
- Risks/study notes: dump helpers are diagnostic only but encode driver assumptions about disk layout, which makes them useful as a schema guide when studying corruption paths.

## `sources/bpf-next/fs/befs/endian.h`
- Purpose: host/disk endian conversion helpers for all primitive and composite BeFS types.
- Key symbols: `fs64_to_cpu`, `cpu_to_fs64`, `fs32_to_cpu`, `fs16_to_cpu`, `fsrun_to_cpu`, `cpu_to_fsrun`, `fsds_to_cpu`.
- Dependencies/integration: keyed off `BEFS_SB(sb)->byte_order`; included transitively by `befs.h`.
- Risks/study notes: this file is the linchpin for mixed-endian image support; incorrect `byte_order` setup in superblock loading would poison all later decoding.

## `sources/bpf-next/fs/befs/inode.c`
- Purpose: validate decoded on-disk BeFS inode records before VFS instantiation.
- Key symbols: `befs_check_inode()`.
- Dependencies/integration: checks magic, self-reported inode address, and `BEFS_INODE_IN_USE`; called from `befs_iget()` in `linuxvfs.c`.
- Risks/study notes: validation is intentionally narrow; deeper structural checks are deferred to datastream/tree consumers.

## `sources/bpf-next/fs/befs/inode.h`
- Purpose: public prototype for inode validation.
- Key symbols: `befs_check_inode()`.
- Dependencies/integration: included by `linuxvfs.c`.
- Risks/study notes: thin header; most inode semantics live in `befs.h` and `linuxvfs.c`.

## `sources/bpf-next/fs/befs/io.c`
- Purpose: low-level read helper translating BeFS inode-address form into block numbers.
- Key symbols: `befs_bread_iaddr()`.
- Dependencies/integration: relies on AG geometry in `befs_sb_info` and `sb_bread()`; used by datastream and potentially other raw-disk readers.
- Risks/study notes: only validates allocation-group upper bound before conversion; the caller is responsible for ensuring the rest of the run is meaningful.

## `sources/bpf-next/fs/befs/io.h`
- Purpose: public prototype for BeFS raw block reads by inode address.
- Key symbols: `befs_bread_iaddr()`.
- Dependencies/integration: included by `datastream.c` and `linuxvfs.c`.
- Risks/study notes: narrow surface; all semantics come from caller-controlled `befs_inode_addr`.

## `sources/bpf-next/fs/befs/linuxvfs.c`
- Purpose: main BeFS VFS driver: mount/reconfigure, inode cache, inode decode, lookup/readdir, NLS translation, export ops, and folio/block mapping.
- Key symbols: `befs_sops`, `befs_dir_operations`, `befs_aops`, `befs_export_operations`, `befs_get_block()`, `befs_lookup()`, `befs_readdir()`, `befs_iget()`, `befs_fill_super()`, `befs_parse_param()`, `befs_show_options()`, `befs_init_fs_context()`, `befs_fs_type`.
- Dependencies/integration: ties together every BeFS helper module; uses `get_tree_bdev()`, `fs_context` parsing, `load_nls*()`, `befs_btree_*`, `befs_check_inode()`, `befs_count_blocks()`, and superblock validation.
- Risks/study notes: read-only policy is enforced by forcing `SB_RDONLY`; encoding conversion failures surface directly in lookup/readdir; study `befs_iget()` for object layout decisions, especially regular-vs-symlink handling and how mount options override on-disk uid/gid.

## `sources/bpf-next/fs/befs/super.c`
- Purpose: decode and validate the BeFS superblock.
- Key symbols: `befs_load_sb()`, `befs_check_sb()`.
- Dependencies/integration: called from `befs_fill_super()` after raw block read; establishes byte order before any later field decoding.
- Risks/study notes: validation rejects dirty/journaled volumes and oversized block sizes; `ag_shift` mismatch is logged but not fatal, so that path is worth understanding during corruption analysis.

## `sources/bpf-next/fs/befs/super.h`
- Purpose: public prototypes for BeFS superblock load/validation.
- Key symbols: `befs_load_sb()`, `befs_check_sb()`.
- Dependencies/integration: used by `linuxvfs.c`.
- Risks/study notes: no extra policy here; all logic is in `super.c`.

## `sources/bpf-next/fs/bfs/Kconfig`
- Purpose: build-time option for SCO UnixWare BFS support.
- Key symbols/config: `CONFIG_BFS_FS` enables the driver; depends on `BLOCK`, selects `BUFFER_HEAD`.
- Dependencies/integration: help text notes read/write `/stand`-style usage and module name `bfs`.
- Risks/study notes: no suboptions; runtime behavior is governed entirely by code.

## `sources/bpf-next/fs/bfs/Makefile`
- Purpose: object composition for the BFS module.
- Key symbols/config: `obj-$(CONFIG_BFS_FS) += bfs.o`, `bfs-objs := inode.o file.o dir.o`.
- Dependencies/integration: `inode.o` owns mount/superblock/inode code, `file.o` block allocation/data I/O, `dir.o` namespace operations.
- Risks/study notes: small driver split; no optional debug object.

## `sources/bpf-next/fs/bfs/bfs.h`
- Purpose: core BFS in-memory structs, helpers, and cross-file declarations.
- Key symbols: `BFS_MAX_LASTI`, `struct bfs_sb_info`, `struct bfs_inode_info`, `BFS_SB()`, `BFS_I()`, `printf` debug/error macro, external op declarations.
- Dependencies/integration: wraps UAPI/disk definitions from `<linux/bfs_fs.h>` and exposes shared lock/bitmap state across `inode.c`, `dir.c`, and `file.c`.
- Risks/study notes: comment documents an important filesystem invariant mismatch: theoretical 512 inodes vs practically fillable 511.

## `sources/bpf-next/fs/bfs/dir.c`
- Purpose: BFS directory iteration and namespace mutation (`create`, `lookup`, `link`, `unlink`, `rename`).
- Key symbols: `bfs_readdir()`, `bfs_fsync()`, `bfs_create()`, `bfs_lookup()`, `bfs_link()`, `bfs_unlink()`, `bfs_rename()`, `bfs_add_entry()`, `bfs_find_entry()`, `bfs_dir_operations`, `bfs_dir_inops`.
- Dependencies/integration: uses fixed-size `struct bfs_dirent` arrays on disk, serializes almost everything with `info->bfs_lock`, and tracks metadata buffer heads through `mmb_*` helpers.
- Risks/study notes: directories are linear scans over fixed-size dirents, so scale is bounded by design; correctness depends on the global lock and on keeping `dir->i_size` aligned to `BFS_DIRENT_SIZE`.

## `sources/bpf-next/fs/bfs/file.c`
- Purpose: BFS regular-file I/O mapping and write-time contiguous block allocation/migration.
- Key symbols: `bfs_file_operations`, `bfs_get_block()`, `bfs_move_block()`, `bfs_move_blocks()`, `bfs_writepages()`, `bfs_read_folio()`, `bfs_write_begin()`, `bfs_bmap()`, `bfs_aops`.
- Dependencies/integration: relies on contiguous extent model stored as `i_sblock`..`i_eblock`, global `bfs_lock`, and generic block helpers (`mpage_writepages`, `block_write_begin`, `generic_block_bmap`).
- Risks/study notes: extending a non-tail file can relocate the whole file to the current filesystem end, which is simple but heavy; comment notes an assumption that inode block accounting cannot race with writeback while relocation occurs.

## `sources/bpf-next/fs/bfs/inode.c`
- Purpose: BFS mount/superblock handling, inode cache, inode read/write/eviction, and filesystem registration.
- Key symbols: `bfs_iget()`, `bfs_write_inode()`, `bfs_evict_inode()`, `bfs_fill_super()`, `bfs_statfs()`, `bfs_alloc_inode()/free_inode()`, `bfs_sops`, `bfs_fs_type`.
- Dependencies/integration: consumes disk structs from `<linux/bfs_fs.h>`, uses `bfs_lock` plus inode bitmap/free-block accounting in `bfs_sb_info`, and plugs into `get_tree_bdev()`.
- Risks/study notes: mount-time scan reconstructs free inode/block state by walking every on-disk inode; root and file inodes are distinguished by `i_vtype`; study the corruption checks in `bfs_fill_super()` and the cleanup/accounting path in `bfs_evict_inode()`.

## `sources/bpf-next/fs/binfmt_elf.c`
- Purpose: ELF executable loader, interpreter loader, auxv/stack setup, memory mapping/ASLR/brk handling, GNU property parsing, and optional ELF core dumping.
- Key symbols: `load_elf_binary()`, `create_elf_tables()`, `elf_map()/elf_load()`, `load_elf_phdrs()`, `load_elf_interp()`, `parse_elf_properties()`, `elf_format`, `elf_core_dump()` and its note helpers under `CONFIG_ELF_CORE`.
- Dependencies/integration: central exec path code calling arch hooks (`SET_PERSONALITY2`, `arch_elf_pt_proc`, `arch_check_elf`, `ARCH_SETUP_ADDITIONAL_PAGES`, `START_THREAD`), VFS file reads, mmap/vm helpers, RNG, credentials, and coredump/regset infrastructure.
- Risks/study notes: very large surface with many compile-time architecture/config branches; important study areas are address-overflow checks, ET_DYN load-bias logic, auxv construction, GNU property validation, and the core-dump note/program-header generation path.
