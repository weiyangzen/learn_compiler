## `sources/bpf-next/fs/proc/vmcore.c`
- Purpose: implements `/proc/vmcore`, exposing the previous kernel’s crash dump as an ELF core file backed by old memory, synthesized ELF headers/notes, and optional device dump/device-RAM extensions.
- Important symbols: global layout state in `vmcore_list`, `elfcorebuf`, `elfnotes_buf`, `vmcore_size`; proc hooks `open_vmcore`, `read_vmcore`, `mmap_vmcore`; callback registry `register_vmcore_cb()` / `unregister_vmcore_cb()` guarded by `vmcore_mutex` and `vmcore_cb_srcu`; ELF-note merge pipeline `merge_note_headers_elf{32,64}()` and PT_LOAD rewriting `process_ptload_program_headers_elf{32,64}()`.
- Dependencies/config: heavily tied to ELF core structures, oldmem accessors (`copy_oldmem_page*`, `elfcorehdr_read*`), procfs, mm/mmap helpers, and optional `CONFIG_PROC_VMCORE_DEVICE_DUMP`, `CONFIG_PROC_VMCORE_DEVICE_RAM`, `CONFIG_MMU`, `CONFIG_S390`.
- Integration role: converts architecture-supplied crash headers into a stable user-visible vmcore layout, updates program-header offsets to match the synthetic file image, zero-fills sparse/non-RAM PFNs, and lets drivers contribute extra dump notes or PT_LOAD device RAM segments.
- Risks: offset math is subtle across header, note, device-dump, and PT_LOAD regions; callback registration after open is explicitly treated as abnormal; mmap path must preserve sparse-hole semantics via zero-page remaps; note parsing trusts `n_namesz/n_descsz` enough to walk remote data and only bounds-check against `p_memsz`.
- Study notes: trace the data flow as `parse_crash_elf_headers()` -> note merge -> PT_LOAD list build -> `__read_vmcore()` / `mmap_vmcore()`; the ABI-relevant part is that exported ELF program headers are rewritten so user space sees one merged `PT_NOTE` plus contiguous `PT_LOAD` file offsets.

## `sources/bpf-next/fs/proc_namespace.c`
- Purpose: backs `/proc/<pid>/{mounts,mountinfo,mountstats}` by walking a task’s mount namespace and formatting mount/superblock metadata through seq_file.
- Important symbols: `mounts_open_common()` acquires `task->nsproxy->mnt_ns` and `task->fs` root snapshot; formatters `show_vfsmnt()`, `show_mountinfo()`, `show_vfsstat()`; `mounts_poll()` reports namespace event changes via `ns->event`.
- Dependencies/config: depends on proc internals for `get_proc_task()`, namespace/mount types, LSM hook `security_sb_show_options()`, and seq helpers like `seq_path_root()`.
- Integration role: acts as procfs glue between per-task namespace state and the generic mount traversal logic in `mounts_op` (declared elsewhere), with different file operations selecting different rendering callbacks.
- Risks: open path has multi-object lifetime management (`task`, `mnt_ns`, `root path`) and carefully unwinds on partial failure; output can skip entries outside the caller’s chroot via `SEQ_SKIP`; formatting is tightly coupled to mount flag semantics.
- Study notes: compare the three show functions to see what each proc file promises: `mounts` is fstab-like, `mountinfo` is structured with propagation tags, and `mountstats` is mostly human-readable diagnostics.

## `sources/bpf-next/fs/pstore/Kconfig`
- Purpose: declares pstore feature selection, defaults, and backend/frontend configuration knobs.
- Important symbols/config: top-level `PSTORE`; frontends `PSTORE_CONSOLE`, `PSTORE_PMSG`, `PSTORE_FTRACE`; backends `PSTORE_RAM`, `PSTORE_BLK`, helper `PSTORE_ZONE`; compression toggle `PSTORE_COMPRESS`; sizing options like `PSTORE_DEFAULT_KMSG_BYTES` and `PSTORE_BLK_*_SIZE`.
- Dependencies: gates features on `BLOCK`, `HAS_IOMEM`, `FUNCTION_TRACER`, `DEBUG_FS`, and selects support libraries such as zlib and Reed-Solomon ECC.
- Integration role: controls which objects in `fs/pstore/Makefile` build and which runtime code paths become available in platform/ram/blk/ftrace/pmsg modules.
- Risks: many size options must align to backend constraints; `PSTORE_BLK` can be configured by both Kconfig and module parameters, with module parameters winning.
- Study notes: this file is the feature matrix for the whole pstore subtree; reading it first clarifies which code in later `.c` files is optional vs always built.

## `sources/bpf-next/fs/pstore/Makefile`
- Purpose: maps Kconfig selections to the pstore object graph.
- Important symbols: `pstore.o` aggregates `inode.o` and `platform.o`, optionally `ftrace.o` and `pmsg.o`; standalone modules/objects are `ramoops.o`, `pstore_zone.o`, and `pstore_blk.o`.
- Dependencies/config: driven by `CONFIG_PSTORE*` symbols from `Kconfig`.
- Integration role: shows the architectural split: core filesystem + platform registry, optional frontends, RAM backend, zone abstraction, and block backend.
- Risks: object composition matters for symbol availability; e.g. `internal.h` inlines differ based on whether feature objects are linked.
- Study notes: use this as the high-level map of pstore layering before diving into code.

## `sources/bpf-next/fs/pstore/blk.c`
- Purpose: provides a pstore backend for block storage, either through a dedicated `pstore_device_info` provider or a best-effort generic block-file path.
- Important symbols: module params `kmsg_size`, `max_reason`, `pmsg_size`, `console_size`, `ftrace_size`, `best_effort`, `blkdev`; registration API `register_pstore_device()` / `unregister_pstore_device()`; generic I/O helpers `psblk_generic_blk_read/write()`; init path `__best_effort_init()`.
- Dependencies/config: uses `pstore_zone` as the actual backend interface, block-layer file access (`filp_open`, `kernel_read/write`, `bdev_nr_bytes`), and early boot helpers when built-in.
- Integration role: translates module/Kconfig sizing into a `pstore_zone_info` registration and optionally synthesizes a backend from a normal block device when no panic-aware driver exists.
- Risks: best-effort mode explicitly lacks dedicated `panic_write`; writes refuse interrupt/IRQ-disabled contexts; visible macros are suspicious, especially `verify_size()` assigning through `dev->zone.name`, which looks inconsistent with later `dev->zone.name = KBUILD_MODNAME`.
- Study notes: the exported ABI here is mostly module parameters and `register_pstore_device()` for non-block providers; compare with `zone.c` to see where storage layout is actually managed.

## `sources/bpf-next/fs/pstore/ftrace.c`
- Purpose: records function-trace events into pstore and exposes a debugfs knob to enable/disable live capture.
- Important symbols: `pstore_ftrace_call()` as the `ftrace_ops` callback; IP mangling helpers `adjust_ip()` / `decode_ip()` for KASLR handling; debugfs control via `record_ftrace` and `pstore_knob_fops`; log merge helper `pstore_ftrace_combine_log()`.
- Dependencies/config: requires `CONFIG_PSTORE_FTRACE`, `ftrace`, debugfs, SMP/CPU encoding helpers, and a backend `psinfo->write`.
- Integration role: frontend module plugged by `platform.c`; writes `struct pstore_ftrace_record` records that `inode.c` later formats for user reading.
- Risks: callback runs in hot tracing context with IRQs disabled and recursion avoidance only; ordering is based on a non-atomic `pstore_ftrace_stamp`, explicitly favoring speed over perfect correctness.
- Study notes: the key ABI is the binary layout of `struct pstore_ftrace_record` plus the timestamp/CPU encoding helpers used across writer and reader paths.

## `sources/bpf-next/fs/pstore/inode.c`
- Purpose: implements the `pstore` filesystem, representing backend records as persistent files under a single-root pseudo-fs.
- Important symbols: `records_list` tracking live dentries, `pstore_sb`, per-file payload wrapper `struct pstore_private`; file ops `pstore_file_operations`; filesystem context parsing for `kmsg_bytes`; record creation `pstore_mkfile()` and backend sweep `pstore_get_records()`.
- Dependencies/config: depends on core pstore types, seq_file for ftrace rendering, ramfs/simplefs helpers, fs_context mount API, and backend callbacks through `psinfo`.
- Integration role: user-visible layer for all pstore backends; on mount or backend registration it populates files from backend records and routes unlink to backend `erase()`.
- Risks: duplicate suppression is keyed by `(type,id,psi)` only; unlink/remove path must coordinate `records_list`, dentry lifetime, and backend erase under separate locks; filesystem is single-superblock global state.
- Study notes: file naming format is `type-backend-id[.enc.z]`; ftrace records are not raw reads but seq-formatted on demand, unlike other record types.

## `sources/bpf-next/fs/pstore/internal.h`
- Purpose: internal interface contract shared across pstore core, filesystems, and optional frontends/backends.
- Important symbols: feature-gated declarations for ftrace/pmsg registration, global `psinfo`, `kmsg_bytes`, and helpers like `pstore_get_backend_records()`, `pstore_record_init()`, `pstore_mkfile()`.
- Dependencies/config: compile-time behavior changes with `CONFIG_PSTORE_FTRACE` and `CONFIG_PSTORE_PMSG`, providing no-op inline stubs when disabled.
- Integration role: centralizes cross-file linkage so `platform.c`, `inode.c`, `ftrace.c`, `pmsg.c`, and backends can stay loosely coupled.
- Risks: global `psinfo` makes much of pstore single-backend-at-a-time by design; callers must respect the feature stubs.
- Study notes: this header is the quickest way to see the internal module boundaries in the pstore subsystem.

## `sources/bpf-next/fs/pstore/platform.c`
- Purpose: core pstore platform layer that owns backend registration, panic/oops capture, optional compression, runtime refresh, and frontend activation.
- Important symbols: global backend pointer `psinfo`; module params `update_ms`, `backend`, `compress`, `kmsg_bytes`; kmsg dumper `pstore_dump()`; registration APIs `pstore_register()` / `pstore_unregister()`; decompression path `decompress_record()`.
- Dependencies/config: uses kmsg_dump, console hooks, workqueue/timer refresh, zlib compression/decompression, and feature frontends from `ftrace.c` and `pmsg.c`.
- Integration role: canonical backend multiplexer for the subsystem: once a backend registers, this layer exposes it to pstorefs, dumps kernel logs, routes console/ftrace/pmsg traffic, and schedules rescans for new records.
- Risks: panic/NMI path deliberately avoids blocking and may skip dumps if `buf_lock` is busy; compression is only intended for `PSTORE_TYPE_DMESG`; only one backend can be active; rescan timer after oops is explicitly called potentially unsafe.
- Study notes: study the write path in order: `pstore_dump()` builds `pstore_record`, optionally compresses, calls `psinfo->write`; read path reverses via backend `read()` then `decompress_record()` before `pstore_mkfile()`.

## `sources/bpf-next/fs/pstore/pmsg.c`
- Purpose: exposes `/dev/pmsg0` so userspace can persist arbitrary log messages into the current pstore backend.
- Important symbols: `write_pmsg()` creates a `PSTORE_TYPE_PMSG` record and delegates to `psinfo->write_user`; registration helpers `pstore_register_pmsg()` / `pstore_unregister_pmsg()` create/destroy the char device and class.
- Dependencies/config: enabled by `CONFIG_PSTORE_PMSG`, depends on a registered backend and standard char-device/device-model helpers.
- Integration role: lightweight frontend activated by `platform.c` when backend flags include `PSTORE_FLAGS_PMSG`.
- Risks: serialization is only a coarse `pmsg_lock`; registration assumes exclusive device/class names; if no backend is active, callers rely on higher-level registration discipline.
- Study notes: unlike dmesg/console, this path uses backend `write_user()` to avoid premature kernel copying when backend supports it.

## `sources/bpf-next/fs/pstore/ram.c`
- Purpose: implements the `ramoops` pstore backend using reserved RAM split into persistent RAM zones for dmesg, console, ftrace, and pmsg.
- Important symbols: module params for region geometry (`mem_address`, `mem_size`, `record_size`, `console_size`, `ftrace_size`, `pmsg_size`, `ecc`, `max_reason`); `struct ramoops_context`; backend ops `ramoops_pstore_read/write/write_user/erase`; probe/init helpers `ramoops_parse_dt()`, `ramoops_init_przs()`, `ramoops_init_prz()`, `ramoops_probe()`.
- Dependencies/config: depends on platform device / DT data, `persistent_ram_*` helpers from `ram_core.c`, pstore core APIs, and optional per-CPU ftrace behavior.
- Integration role: concrete crash-log backend that registers a populated `struct pstore_info` with the pstore core, sourcing records from reserved RAM that survives reboot.
- Risks: record layout depends on custom header `"====<sec>.<usec>-<C|D>\n"` for dmesg; invalid/missing headers cause stored dumps to be zapped; region sizing is fragile and rounded down to powers of two, which can silently shrink requested capacity.
- Study notes: understand this as two layers: geometry/setup of PRZs at probe time, then pstore callbacks that translate PRZ contents into `pstore_record` objects.

## `sources/bpf-next/fs/pstore/ram_core.c`
- Purpose: provides the low-level persistent RAM circular-buffer implementation, including optional Reed-Solomon ECC and physical-memory mapping.
- Important symbols: on-media/in-RAM header `struct persistent_ram_buffer`; buffer mutators `buffer_start_add()`, `buffer_size_add()`, `persistent_ram_write*()`; ECC helpers `persistent_ram_init_ecc()`, `persistent_ram_update_ecc()`, `persistent_ram_ecc_old()`; mapping helpers `persistent_ram_vmap()`, `persistent_ram_iomap()`, `persistent_ram_new()`.
- Dependencies/config: uses RSLIB, vmalloc/ioremap/vmap, atomic counters, and `persistent_ram_zone` from `ram_internal.h`.
- Integration role: reusable storage primitive used by `ram.c`; defines the actual ring-buffer and ECC semantics of ramoops records.
- Risks: wraparound math, mixed atomic/spinlock updates, and ECC-space subtraction from usable buffer size are all easy sources of corruption; `persistent_ram_write_user()` updates ECC even if user copy partially fails.
- Study notes: ABI-relevant layout is header `sig/start/size` followed by data and trailing ECC bytes; `persistent_ram_save_old()` linearizes the ring for later readers.

## `sources/bpf-next/fs/pstore/ram_internal.h`
- Purpose: declares the internal persistent-RAM zone structure and APIs used by the ramoops backend.
- Important symbols: flags `PRZ_FLAG_NO_LOCK`, `PRZ_FLAG_ZAP_OLD`; `struct persistent_ram_zone` fields for mapped memory, ECC state, and saved old logs; prototypes for create/free/read/write/zap helpers.
- Dependencies/config: pulls in `linux/pstore_ram.h` for public ECC and platform definitions.
- Integration role: the contract between `ram.c` and `ram_core.c`.
- Risks: comments make locking expectations explicit: some zones are intentionally lockless for cross-CPU ftrace writes.
- Study notes: read the struct comments closely; they summarize the persistent-memory layout better than the implementation does.

## `sources/bpf-next/fs/pstore/zone.c`
- Purpose: implements `pstore/zone`, an intermediate backend that manages several in-memory zones and flushes/reconstructs them against a single storage backend.
- Important symbols: storage headers `struct psz_buffer` and `struct psz_kmsg_header`; runtime `struct pstore_zone` and global `struct psz_context`; write/recovery/erase/read machinery `psz_zone_write()`, `psz_recovery()`, `psz_pstore_write()`, `psz_pstore_read()`, `register_pstore_zone()`.
- Dependencies/config: depends on `linux/pstore_zone.h`, delayed work for background flushing, pstore core registration, and optional backend `panic_write`.
- Integration role: abstraction layer used by block backends and other persistent-storage providers to present pstore record classes without each backend reinventing circular-buffer/recovery logic.
- Risks: the visible `check_size` macro looks wrong, using `info->name` where numeric fields are expected, which is a strong red flag for correctness/compileability; recovery and dirty-flush logic is stateful and must handle normal boot, panic, and broken-zone retries differently.
- Study notes: separate the two data models: `zone->buffer` is current writable state, `zone->oldbuf` is recovered pre-erase data exposed to readers; kmsg zones also carry a second header with reason/count/compression metadata.

## `sources/bpf-next/fs/qnx4/Kconfig`
- Purpose: declares build-time support for the read-only QNX4 filesystem driver.
- Important symbols/config: `QNX4FS_FS`, `depends on BLOCK`, `select BUFFER_HEAD`.
- Dependencies: requires block-device support and old buffer-head based I/O.
- Integration role: simple gate for the `qnx4` module in the Makefile.
- Risks: help text notes read-only status; any write-oriented code would be incomplete by design.
- Study notes: the “QNX 4 and QNX 6” wording in help is broader than the actual implementation here, which is clearly the QNX4 driver.

## `sources/bpf-next/fs/qnx4/Makefile`
- Purpose: builds the QNX4 filesystem module/object set.
- Important symbols: `qnx4-objs := inode.o dir.o namei.o bitmap.o`.
- Dependencies/config: controlled by `CONFIG_QNX4FS_FS`.
- Integration role: shows that inode/superblock logic is central, with separate directory, lookup, and bitmap helpers.
- Risks: no write-path objects are present, matching the read-only design.
- Study notes: useful as a quick map of the driver surface area.

## `sources/bpf-next/fs/qnx4/bitmap.c`
- Purpose: counts free blocks by scanning the on-disk bitmap inode’s extents.
- Important symbols: `qnx4_count_free_blocks()` derives bitmap start and size from `qnx4_sb(sb)->BitMap`, reads blocks with `sb_bread()`, and uses `memweight()` to count allocated bits.
- Dependencies/config: depends on `qnx4_sb_info` populated during mount and buffer-head block I/O.
- Integration role: supplies `statfs()` free-space reporting in `inode.c`.
- Risks: any bitmap I/O failure stops counting early and returns a partial total; the code trusts superblock-copied bitmap metadata.
- Study notes: `total_free = bytes * BITS_PER_BYTE - memweight(...)` shows the bitmap convention directly: set bits mean used blocks.

## `sources/bpf-next/fs/qnx4/dir.c`
- Purpose: implements directory iteration for QNX4.
- Important symbols: `qnx4_readdir()` maps directory file offsets to blocks via `qnx4_block_map()`, interprets each slot as `union qnx4_directory_entry`, uses `get_entry_fname()`, and emits entries with `dir_emit()`.
- Dependencies/config: depends on directory-entry layout helpers from `qnx4.h` and lookup op `qnx4_lookup`.
- Integration role: user-visible readdir path for mounted QNX4 directories.
- Risks: inode number reconstruction differs for inline entries vs link entries; I/O errors terminate the scan quietly by returning `0`.
- Study notes: the code walks fixed-size directory entries, not variable-length records; `ctx->pos` is advanced in directory-entry units.

## `sources/bpf-next/fs/qnx4/inode.c`
- Purpose: owns mount/superblock setup, inode instantiation, block mapping through extents/xblk chains, and statfs for QNX4.
- Important symbols: mount pipeline `qnx4_fill_super()` / `qnx4_checkroot()` / `qnx4_get_tree()`; block lookup `qnx4_block_map()` and `try_extent()`; inode reader `qnx4_iget()`; aops `qnx4_aops`; inode cache lifecycle.
- Dependencies/config: buffer-head I/O, fs_context mount API, qnx4 on-disk structs, and the bitmap helper from `bitmap.c`.
- Integration role: core filesystem implementation tying the raw on-disk inode/extents format to VFS objects.
- Risks: extent-chain traversal has early returns on I/O/signature errors and can leak semantics if corrupted metadata is trusted; filesystem is forcibly reconfigured read-only.
- Study notes: the bitmap inode is discovered by scanning the root directory for `.bitmap`, then copied into `qnx4_sb_info`; that inode powers free-space accounting later.

## `sources/bpf-next/fs/qnx4/namei.c`
- Purpose: performs pathname lookup inside QNX4 directories.
- Important symbols: `qnx4_match()`, `qnx4_find_entry()`, and `qnx4_lookup()`.
- Dependencies/config: relies on `qnx4_block_map()`, fixed-size directory entries, and link-entry resolution through `struct qnx4_link_info`.
- Integration role: connects VFS lookup to on-disk directory scanning and inode-number derivation.
- Risks: scanning is linear; corrupted link entries can redirect inode lookup; code comments document a QNX quirk where new files may appear twice with one unusable placeholder entry.
- Study notes: lookup returns `d_splice_alias()` with an inode produced by `qnx4_iget()`, which is standard VFS alias handling for directories and hard links.

## `sources/bpf-next/fs/qnx4/qnx4.h`
- Purpose: shared internal definitions and helpers for the QNX4 driver.
- Important symbols: `struct qnx4_sb_info`, `struct qnx4_inode_info`, helper accessors `qnx4_sb()`, `qnx4_i()`, `qnx4_raw_inode()`, directory union `union qnx4_directory_entry`, and `get_entry_fname()`.
- Dependencies/config: includes `linux/qnx4_fs.h` for on-disk structure definitions.
- Integration role: encapsulates the gcc-union-field-size workaround and centralizes driver-private VFS state.
- Risks: `get_entry_fname()` depends on status bits to distinguish inode vs link entries; wrong status interpretation breaks both readdir and lookup.
- Study notes: the large comment around `de_name[48]` is important: it documents a compiler-driven layout workaround, not just a cosmetic union trick.

## `sources/bpf-next/fs/qnx6/Kconfig`
- Purpose: declares build-time support and debug mode for the read-only QNX6 filesystem driver.
- Important symbols/config: `QNX6FS_FS`, `QNX6FS_DEBUG`; depends on `BLOCK && CRC32`; selects `BUFFER_HEAD`.
- Dependencies: CRC32 is required because superblock validation checks CRCs.
- Integration role: gates the qnx6 module and optional `-DDEBUG` logging.
- Risks: help text emphasizes read-only status; debug mode materially changes logging volume.
- Study notes: `QNX6FS_DEBUG` maps directly to `ccflags` in the Makefile.

## `sources/bpf-next/fs/qnx6/Makefile`
- Purpose: builds the QNX6 filesystem and its optional debug instrumentation.
- Important symbols: `qnx6-objs := inode.o dir.o namei.o super_mmi.o`; `ccflags-$(CONFIG_QNX6FS_DEBUG) += -DDEBUG`.
- Dependencies/config: controlled by `CONFIG_QNX6FS_FS` and `CONFIG_QNX6FS_DEBUG`.
- Integration role: shows that MMI-superblock support is a separate compilation unit.
- Risks: debug logging is compile-time, not runtime.
- Study notes: the presence of `super_mmi.o` signals that the driver supports a second superblock flavor/placement scheme.

## `sources/bpf-next/fs/qnx6/dir.c`
- Purpose: implements directory iteration and name lookup helpers for QNX6, including long-filename support stored in a separate longfile tree.
- Important symbols: `qnx6_readdir()`, `qnx6_dir_longfilename()`, `qnx6_find_ino()`, `qnx6_longname()`, checksum helper `qnx6_lfile_checksum()`.
- Dependencies/config: relies on pagecache/folio reads, `QNX6_SB(sb)->longfile`, mount option `MMI_FS`, and endian helpers from `qnx6.h`.
- Integration role: decodes short directory entries inline and resolves long-name references through the dedicated longfilename inode tree.
- Risks: longfilename entries require `de_size == 0xff`; checksum mismatches are only logged for non-MMI filesystems; lookup is linear with a rotating start hint.
- Study notes: the split between directory entry and long-name payload is the most important on-disk format detail in this file.

## `sources/bpf-next/fs/qnx6/inode.c`
- Purpose: core QNX6 mount, superblock validation/selection, inode loading, block mapping through multi-level pointer trees, and statfs support.
- Important symbols: mount pipeline `qnx6_fill_super()` with dual-superblock CRC/serial selection; endian-aware block resolver `qnx6_get_devblock()` / `qnx6_block_map()`; inode loader `qnx6_iget()`; mount option parser for `mmi_fs`; private inode helpers for `Inode` and `Longfile` root nodes.
- Dependencies/config: depends on CRC32, buffer-head and folio pagecache APIs, fs_context mount API, and optional `qnx6_mmi_fill_super()`.
- Integration role: main bridge from raw QNX6 disk layout to VFS, including filesystem-wide endianness handling and alternate MMI superblock handling.
- Risks: pointer-tree walking trusts `di_filelevels` within a configured maximum; missing `brelse()` on some error returns in `qnx6_block_map()` would be worth checking closely; mount is hard read-only.
- Study notes: the driver chooses the active superblock by comparing `sb_serial`; understanding `s_blks_off`, `s_ptrbits`, and the private `inodes`/`longfile` pseudo-inodes is key to the rest of the implementation.

## `sources/bpf-next/fs/qnx6/namei.c`
- Purpose: performs pathname lookup for QNX6.
- Important symbols: `qnx6_lookup()` and delegated search helper `qnx6_find_ino()`.
- Dependencies/config: depends on long-name limit `QNX6_LONG_NAME_MAX` and inode loader `qnx6_iget()`.
- Integration role: thin VFS lookup wrapper over the directory scanning logic in `dir.c`.
- Risks: names longer than `QNX6_LONG_NAME_MAX` are rejected immediately; all other lookup complexity is hidden in `qnx6_find_ino()`.
- Study notes: this file is intentionally small; most interesting lookup behavior lives in `dir.c`.

## `sources/bpf-next/fs/qnx6/qnx6.h`
- Purpose: shared internal definitions, endian-conversion helpers, mount-option macros, and cross-file declarations for the QNX6 driver.
- Important symbols: `struct qnx6_sb_info`, `struct qnx6_inode_info`, accessors `QNX6_SB()` / `QNX6_I()`, endian helpers `fs{16,32,64}_to_cpu()` and `cpu_to_fs*()`, mount-option macros, `BYTESEX_LE/BE`.
- Dependencies/config: includes `linux/qnx6_fs.h`; optional debug declaration under `CONFIG_QNX6FS_DEBUG`.
- Integration role: central abstraction for byte-order awareness and private superblock/inode state.
- Risks: nearly every on-disk field access depends on these helpers, so `s_bytesex` must be initialized correctly before deeper parsing.
- Study notes: this header is the semantic backbone of the QNX6 code; it explains why the rest of the driver can look relatively byte-order-agnostic.

## `sources/bpf-next/fs/qnx6/super_mmi.c`
- Purpose: handles mounting the MMI variant of QNX6 by validating/copying `qnx6_mmi_super_block` data into a normal `qnx6_super_block` shape.
- Important symbols: `qnx6_mmi_fill_super()`, `qnx6_mmi_copy_sb()`.
- Dependencies/config: buffer-head I/O, CRC32 validation, and the QNX6 shared helpers/types.
- Integration role: optional alternate superblock reader used when the `mmi_fs` mount option is set.
- Risks: active superblock is chosen by serial comparison after copying into a temporary normalized structure; any mismatch between MMI and standard layouts outside copied fields would be easy to miss.
- Study notes: this file is format-adaptation glue, not a full alternate filesystem implementation.

## `sources/bpf-next/fs/quota/Kconfig`
- Purpose: declares the generic quota subsystem, optional user-visible reporting, debug checks, and supported on-disk quota formats.
- Important symbols/config: `QUOTA`, `QUOTA_NETLINK_INTERFACE`, `QUOTA_DEBUG`, hidden `QUOTA_TREE`, format modules `QFMT_V1` and `QFMT_V2`, hidden `QUOTACTL`.
- Dependencies: `QUOTA_NETLINK_INTERFACE` needs `NET`; `QFMT_V2` selects `QUOTA_TREE`.
- Integration role: build-time switchboard for the quota subtree, separating generic control from specific on-disk formats.
- Risks: `PRINT_QUOTA_WARNING` is marked obsolete and `BROKEN`; kernel/userspace expectations vary by format choice.
- Study notes: the hidden `QUOTACTL` symbol is important because other code may depend on quota-control support even when full quota accounting is not selected.

## `sources/bpf-next/fs/quota/Makefile`
- Purpose: maps quota Kconfig options to object files.
- Important symbols: `dquot.o` for core quota support, `quota_v1.o`, `quota_v2.o`, `quota_tree.o`, generic control helpers `quota.o` and `kqid.o`, optional `netlink.o`.
- Dependencies/config: object inclusion tracks the Kconfig matrix directly.
- Integration role: reveals the quota layering: core accounting, format-specific parsers, tree support, control ABI, and notification transport.
- Risks: `QUOTACTL` can build parts of the quota control plane even without `QUOTA=y`.
- Study notes: use this file to separate “format support” from “generic quota infrastructure” when reading the rest of the quota subsystem.

## `sources/bpf-next/fs/quota/compat.h`
- Purpose: defines 32-bit compatibility versions of quota ioctl/stat structures for compat syscalls.
- Important symbols: `struct compat_if_dqblk`, `struct compat_fs_qfilestat`, `struct compat_fs_quota_stat`.
- Dependencies/config: depends on `linux/compat.h` scalar types.
- Integration role: ABI bridge between native kernel quota internals and compat userspace layouts on mixed-width systems.
- Risks: these structs are ABI-sensitive; field order, width, and signedness must remain stable.
- Study notes: this file is small but important for syscall/tooling compatibility, especially for quota control utilities running in compat mode.
