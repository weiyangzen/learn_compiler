## `sources/bpf-next/fs/romfs/super.c`
- Purpose: core ROMFS superblock and inode implementation for block- or MTD-backed mounts. It wires mount context setup, superblock validation, inode instantiation, directory traversal, page-backed file reads, stats, and module registration.
- Important symbols/configuration: `romfs_modemap` maps on-disk type bits to Linux modes; `romfs_read_folio()` serves regular-file data through `romfs_dev_read()`; `romfs_readdir()` and `romfs_lookup()` walk ROMFS linked directory entries; `romfs_iget()` resolves hard-link chains and initializes inode ops/fops; `romfs_fill_super()` validates magic/checksum and creates the root dentry; `romfs_get_tree()` chooses `get_tree_mtd()` or `get_tree_bdev()` under `CONFIG_ROMFS_ON_MTD` / `CONFIG_ROMFS_ON_BLOCK`.
- Dependencies: heavily depends on helpers/macros from `internal.h` (`ROMFS_I`, `ROMFH_*`, `romfs_dev_read`, `romfs_maxsize`, string helpers) plus VFS primitives (`iget_locked`, `d_make_root`, `address_space_operations`).
- Integration role: this is the mount-time and inode-time bridge between ROMFS image format and generic VFS. Regular files use `romfs_ro_fops` from elsewhere; symlinks use pagecache-backed symlink ops; device nodes go through `init_special_inode()`.
- Risks: `romfs_readdir()` returns `0` even after read errors, so failure is mostly converted into early EOF; checksum validation is only done for the initial superblock, with a `XXX` note in `romfs_iget()` for per-inode checks; `sb->s_fs_info` is used as an integer-sized image-size slot via cast, which is compact but non-obvious.
- Study notes: root inode position is derived from superblock name length and ROMFS header padding rules; directory inode `i_size` is set to metadata size, not child span; hard links are represented as chained headers whose `spec` points at the real inode.

## `sources/bpf-next/fs/select.c`
- Purpose: shared implementation of `select`, `pselect`, `poll`, and `ppoll`, including compat entry points, timeout handling, waiter registration, restart semantics, and busy-poll support.
- Important symbols/configuration: `poll_wqueues` lifecycle is managed by `poll_initwait()`, `poll_get_entry()`, and `poll_freewait()`; `__pollwake()`/`poll_schedule_timeout()` form the memory-ordering pair for wakeup correctness; `do_select()` scans bitsets and calls `vfs_poll()` per fd; `do_poll()` does the same for `struct pollfd`; `poll_select_finish()` rewrites remaining timeout unless `STICKY_TIMEOUTS` is set; compat variants mirror native logic.
- Dependencies: VFS `vfs_poll`, waitqueue API, high-resolution timers, signal mask helpers, busy-poll networking hooks (`net_busy_loop_on`, `busy_loop_current_time`, `busy_loop_timeout`), and user-copy helpers.
- Integration role: central syscall-layer glue between userspace multiplexing APIs and per-file `->poll()` implementations. All fd readiness semantics ultimately come from each file’s `vfs_poll()` result.
- Risks: duplicated native/compat logic must stay aligned; bitmap sizing and stack-vs-heap allocation paths are performance-sensitive; hot paths rely on subtle barriers and RCU/open-fd validation in `max_select_fd()`; restart behavior uses `-ERESTARTNOHAND`, so callers must preserve timeout state carefully.
- Study notes: `select` uses six bitmaps for input/output/exception plus result sets; zero timeout disables waiter registration immediately; readiness counting increments once per satisfied interest bit, not once per fd.

## `sources/bpf-next/fs/seq_file.c`
- Purpose: generic sequential virtual-file framework used by procfs/debugfs/sysfs-style producers to emit record streams with seek/read support.
- Important symbols/configuration: `seq_open()` allocates `struct seq_file` and binds caller-provided `seq_operations`; `traverse()` replays iteration to reach a file offset; `seq_read_iter()` handles buffered record generation, overflow growth, and partial-copy state; `single_open()`/`single_release()` provide one-record convenience wrappers; formatting helpers include `seq_printf`, `seq_put*`, `seq_write`, `seq_escape_mem`, `seq_hex_dump`, and path printers.
- Dependencies: `struct seq_operations` callbacks from clients, VFS file ops, iterator/copy helpers, path formatting helpers (`d_path`, `dentry_path`, `__d_path`), and list/hlist traversal primitives.
- Integration role: foundational infrastructure for many synthetic kernel files. Client code supplies iteration and rendering; this file supplies locking, offset semantics, buffer growth, and helper output APIs.
- Risks: client `.next()` must advance position, or the framework logs and force-increments; offset seeking is O(records) due to `traverse()` replay; oversized records repeatedly trigger buffer doubling via `-EAGAIN`; `single_open()` allocates a private `seq_operations` object that must be released with `single_release()`.
- Study notes: overflow is represented by forcing `count == size`; `seq_read_iter()` accumulates multiple records into one buffer fill when space allows; helper start/next functions exist for plain lists, RCU lists, hlists, and percpu hlists.

## `sources/bpf-next/fs/signalfd.c`
- Purpose: implements `signalfd`/`signalfd4`, exposing queued signals as readable records on an anonymous inode file descriptor.
- Important symbols/configuration: `struct signalfd_ctx` stores the monitored mask; `signalfd_poll()` checks thread and shared pending queues under `siglock`; `signalfd_dequeue()` blocks or returns `-EAGAIN` depending on nonblocking mode; `signalfd_copyinfo()` translates `kernel_siginfo_t` into fixed-size `struct signalfd_siginfo`; `do_signalfd4()` creates or reconfigures an fd and strips `SIGKILL`/`SIGSTOP` from the mask.
- Dependencies: signal core helpers (`dequeue_signal`, `next_signal`, `siginfo_layout`), anon-inode support, poll/read_iter VFS hooks, compat syscall wrappers, and proc fdinfo support.
- Integration role: bridges task signal delivery with file-descriptor based event loops. It lets `poll`/`select`/`epoll` consume signals without traditional handlers.
- Risks: semantics are strictly “current task’s sighand”; mask updates on an existing fd mutate shared context in place; `signalfd_poll()` assumes `current->sighand` and current task context; synchronous-only siginfo layouts are still serialized if injected asynchronously.
- Study notes: reads return whole 128-byte records only; after the first dequeued signal in a multi-record read, the code forces nonblocking behavior for subsequent dequeues in the same call.

## `sources/bpf-next/fs/smb/Kconfig`
- Purpose: top-level SMB subtree configuration aggregator.
- Important symbols/configuration: sources client, server, and RDMA sub-Kconfigs; `SMBFS` is a hidden tristate that defaults on when either `CIFS` or `SMB_SERVER` is enabled; `SMB_KUNIT_TESTS` provides shared SMB KUnit enablement gated by `SMBFS && KUNIT`.
- Dependencies: subordinate Kconfig files under `fs/smb/client`, `server`, and `smbdirect`.
- Integration role: establishes umbrella build toggles so shared SMB code/tests can exist independently of client/server selection details.
- Risks: default propagation means enabling client or server implicitly enables `SMBFS`; test config is developer-oriented and should not be assumed in production kernels.
- Study notes: this file is mostly policy and composition, not feature logic.

## `sources/bpf-next/fs/smb/Makefile`
- Purpose: top-level Kbuild dispatcher for SMB subdirectories.
- Important symbols/configuration: `common/` builds with `CONFIG_SMBFS`; `smbdirect/` with `CONFIG_SMBDIRECT`; `client/` with `CONFIG_CIFS`; `server/` with `CONFIG_SMB_SERVER`.
- Dependencies: Kconfig-selected symbols determine which subtrees are entered.
- Integration role: splits the SMB codebase into independently selectable build units while still allowing shared `common/` code.
- Risks: `common/` is tied to umbrella `CONFIG_SMBFS`, so client/server selections indirectly control shared code availability.
- Study notes: no per-object logic here; it is purely directory-level composition.

## `sources/bpf-next/fs/smb/client/Kconfig`
- Purpose: configuration surface for the CIFS/SMB client, its legacy protocol support, security features, caching, RDMA, compression, and tests.
- Important symbols/configuration: `CIFS` selects broad crypto, keyring, DNS, ASN.1, and netfs support; `CIFS_ALLOW_INSECURE_LEGACY` gates SMB1/SMB2.0 paths; `CIFS_UPCALL`, `CIFS_DFS_UPCALL`, and `CIFS_SWN_UPCALL` enable userspace-assisted auth/name-resolution/witness flows; `CIFS_SMB_DIRECT`, `CIFS_FSCACHE`, `CIFS_ROOT`, and `CIFS_COMPRESSION` gate optional transport/caching features; `SMB1_KUNIT_TESTS` depends on legacy support.
- Dependencies: standard networking plus selected crypto and helper subsystems; several options depend on module-vs-builtin combinations (`CIFS_FSCACHE`, `CIFS_SMB_DIRECT`).
- Integration role: compile-time feature matrix for most client-side behavior seen in the adjacent source files.
- Risks: insecure legacy protocols stay enabled by default; many helpers rely on userspace daemons/upcalls, so enabling the config does not guarantee runtime functionality; options like debug key dumping are explicitly unsafe.
- Study notes: Kconfig help text is unusually operational, documenting protocol dialect expectations and intended deployment environments.

## `sources/bpf-next/fs/smb/client/Makefile`
- Purpose: Kbuild recipe for the CIFS client module, including generated sources and feature-conditional objects.
- Important symbols/configuration: `cifs-y` lists the core client objects; feature toggles append objects for xattrs, SPNEGO, DFS, SWN, FS-Cache, SMB Direct, rootfs, compression, and legacy SMB1 support; Perl generators create SMB1/SMB2 status mapping tables; KUnit tests build separate objects.
- Dependencies: generated ASN.1 outputs (`cifs_spnego_negtokeninit.asn1.c/.h`), Perl scripts `gen_smb1_mapping` / `gen_smb2_mapping`, and a shared SMB2 status header from `../common/`.
- Integration role: reveals which source files are core versus optional and which pieces are generated during the build.
- Risks: generated error-map tables are build-time artifacts, so debugging status handling often requires understanding the generator inputs rather than just checked-in C; SMB1 code is entirely compiled out without `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.
- Study notes: `ccflags-y += -I$(src)` exists for trace events; `targets += ...` delegates cleanup/tracking to Kbuild.

## `sources/bpf-next/fs/smb/client/asn1.c`
- Purpose: minimal ASN.1/SPNEGO decode glue for CIFS session setup.
- Important symbols/configuration: `decode_negTokenInit()` runs the generated BER decoder against `cifs_spnego_negtokeninit_decoder`; `cifs_gssapi_this_mech()` verifies outer SPNEGO OID; `cifs_neg_token_init_mech_type()` sets capability booleans on `TCP_Server_Info` for Kerberos, MS Kerberos, NTLMSSP, IAKerb, and U2U.
- Dependencies: generated ASN.1 decoder header, OID registry lookup helpers, CIFS debug logging, and `TCP_Server_Info` security fields.
- Integration role: parses server-provided security negotiation blobs and records which auth mechanisms the server advertises.
- Risks: unknown mech OIDs are logged and ignored rather than failing, except for an unexpected outer SPNEGO OID; success is returned as `1/0` rather than errno-style, so call sites must treat it as a boolean decoder result.
- Study notes: this file is intentionally thin because the ASN.1 grammar-generated decoder does the structural parsing.

## `sources/bpf-next/fs/smb/client/cached_dir.c`
- Purpose: directory-handle cache for SMB2/SMB3 directory opens, including lease-backed reuse, lazy cleanup, and invalidation on reconnect or lease break.
- Important symbols/configuration: `open_cached_dir()` is the main acquisition path and can compound `SMB2_open` with `SMB2_query_info`; `find_or_create_cached_dir()` manages the cache list and construction races; `cached_dir_lease_break()` invalidates an entry on lease break; `invalidate_all_cached_dirs()` and `free_cached_dirs()` tear down caches during reconnect/unmount; the laundromat worker ages out entries using `dir_cache_timeout`.
- Dependencies: many CIFS internals (`cifs_pick_channel`, path conversion, SMB2 create/query helpers, lease parsing, reconnect replay helpers, workqueues, tcon refs). Structure definitions live in `cached_dir.h`.
- Integration role: performance layer above normal directory opens, letting later lookups/readdir logic reuse durable leased handles and cached metadata.
- Risks: concurrency is intricate. Validity depends on both `time` and `has_lease`; `close_cached_dir_locked()` assumes refcount invariants; some cleanup paths steal a “lease reference” instead of doing a normal put; dentry lifetime is split across multiple workqueues. Misordering here would produce use-after-free or leaked server opens.
- Study notes: cached entries are indexed both by path and sometimes matched by `dentry`; parent cached-dir lease keys can be propagated into child opens; failure paths remove partially constructed entries from the list before final close.

## `sources/bpf-next/fs/smb/client/cached_dir.h`
- Purpose: public structure and API definitions for CIFS cached directory handles and per-directory cached dirent state.
- Important symbols/configuration: `struct cached_fid` holds lease state, SMB fid, dentry, refcount, work items, and embedded `smb2_file_all_info`; `struct cached_dirents` tracks per-open dirent cache validity and accounting; `struct cached_fids` is the per-tcon cache container with active and dying lists plus aggregate counters; `is_valid_cached_dir()` requires both `time` and `has_lease`.
- Dependencies: CIFS core types (`cifs_fid`, `cifs_tcon`, `cifs_fattr`, `smb2_file_all_info`) and workqueue/refcount/list primitives.
- Integration role: shared contract between cache implementation and the rest of the client. The counters exposed here are later surfaced in debug output.
- Risks: comments document lock requirements only for list access, not for all field mutations; `file_all_info` must remain last because of its flexible-array-member ancestry; validity is lease-based, so callers must not treat mere presence on a list as safe.
- Study notes: module-wide byte accounting is exported via `cifs_dircache_bytes_used`.

## `sources/bpf-next/fs/smb/client/cifs_debug.c`
- Purpose: CIFS debug/procfs support, plus assorted dump helpers and runtime tunables.
- Important symbols/configuration: `cifs_dump_mem()` and `cifs_dump_mids()` are low-level dump helpers; proc show handlers expose `DebugData`, `open_files`, `open_dirs`, `Stats`, booleans like `cifsFYI`, `traceSMB`, `LinuxExtensionsEnabled`, `LookupCacheEnabled`, security flags, and mount parameter metadata; `cifs_debug_dirs_proc_write()` can invalidate all cached dirs when written `0`.
- Dependencies: seq_file helpers, procfs, many global CIFS lists/counters/locks, DFS/SMB Direct/SWN optional hooks, and mount parameter table `smb3_fs_parameters`.
- Integration role: primary observability and live-tuning surface for the CIFS client in `/proc/fs/cifs/*`.
- Risks: show functions walk deep global object graphs under multiple locks and can become contention points; writable proc knobs mutate global behavior and security policy at runtime; `cifs_security_flags_proc_write()` must preserve consistency between MAY/MUST flags manually.
- Study notes: `open_dirs` exposes the cached-dir subsystem’s per-tcon and per-entry accounting, making this file a useful map for how directory caching is expected to behave.

## `sources/bpf-next/fs/smb/client/cifs_debug.h`
- Purpose: debugging/logging interface and macros for the CIFS client.
- Important symbols/configuration: defines `CIFS_INFO`, `CIFS_RC`, `CIFS_TIMER`, message classes `VFS`, `FYI`, `NOISY`, `ONCE`, and macros `cifs_dbg`, `cifs_server_dbg`, `cifs_tcon_dbg`, `cifs_info`; under `CONFIG_CIFS_DEBUG`, FYI output depends on runtime `cifsFYI`.
- Dependencies: printk family plus caller-visible `server`/`tcon` locals for the scoped macros.
- Integration role: centralizes logging policy so callers choose severity/category instead of formatting raw printk calls.
- Risks: macros assume specific local variable names in scoped variants; logging behavior changes materially with `CONFIG_CIFS_DEBUG2`; in non-debug builds most debug calls compile to dead code, so side effects inside arguments would be hazardous.
- Study notes: comments explicitly prefer tracepoints for complex developer-only diagnostics and reserve `VFS` for always-visible errors.

## `sources/bpf-next/fs/smb/client/cifs_fs_sb.h`
- Purpose: mount-superblock private state and mount flag definitions for CIFS.
- Important symbols/configuration: many `CIFS_MOUNT_*` bit flags define mount semantics such as permission checks, inode numbering, prefix-path handling, dir-handle cache disablement, DFS disablement, and cache assumptions; `struct cifs_sb_info` stores tcon linkage, NLS table, fs context, mount flags, prepath, and root dentry.
- Dependencies: rbtrees, delayed work, RCU, and CIFS-specific link/context types from elsewhere.
- Integration role: shared mount-state carrier used across lookup/path/unicode/caching code. For example, `prepath` and `CIFS_MOUNT_USE_PREFIX_PATH` are consumed by cached-dir path logic; remap flags are consumed by unicode helpers.
- Risks: many behaviors are bitfield-driven and globally affect path translation, security, and caching; comments indicate some flags exist to mirror or override VFS state, so divergence between mount flags and superblock flags is possible.
- Study notes: `root` becomes valid only after mount completes, which matters for code like cached-dir open that rejects a NULL root.

## `sources/bpf-next/fs/smb/client/cifs_ioctl.h`
- Purpose: UAPI-adjacent ioctl structure and opcode definitions for CIFS/SMB3 mounts.
- Important symbols/configuration: structs expose mount info, tcon info, snapshot enumeration, passthrough query/set/fsctl requests, encryption key dump formats, and notify request/reply payloads; ioctl numbers range from `CIFS_IOC_COPYCHUNK_FILE` through `CIFS_IOC_GET_TCON_INFO`, plus `CIFS_IOC_SHUTDOWN`.
- Dependencies: SMB constants like `SMB2_NTLMV2_SESSKEY_SIZE` and `SMB3_SIGN_KEY_SIZE`, and userspace/kernel ioctl encoding macros.
- Integration role: ABI contract between userspace tools and CIFS ioctl handlers elsewhere in the client.
- Risks: packed structs freeze layout and alignment; key-dump ioctls intentionally expose sensitive material; legacy fixed-size key dump does not cover newer wider ciphers, hence the newer variable-length full-key structure.
- Study notes: `smb3_full_key_debug_info` is an extensible “header + concatenated variable payload” ABI, so parsers must honor the returned length fields rather than assume fixed offsets.

## `sources/bpf-next/fs/smb/client/cifs_spnego.c`
- Purpose: CIFS SPNEGO upcall key management, including request-key description construction and a dedicated key type/keyring.
- Important symbols/configuration: `cifs_spnego_key_type` defines instantiate/destroy/describe behavior; `cifs_get_spnego_key()` builds a description string including protocol version, host, IP, security mech, uid/creduid, optional username, pid, and upcall target before calling `request_key()` under `spnego_cred`; `init_cifs_spnego()` creates a private thread keyring and registers the key type.
- Dependencies: Linux keyring subsystem, CIFS session/server state, security mechanism flags populated by negotiation, and CIFS debug/trace helpers.
- Integration role: supplies the auth material fetch path used when CIFS relies on userspace helpers for Kerberos/SPNEGO session setup.
- Risks: description-string format is effectively an ABI with userspace request-key helpers; auth mechanism fallback silently chooses `krb5` if the server auth type is unknown/missing; lifetime of `spnego_cred` and its keyring is global to the module.
- Study notes: the custom key payload is raw preparsed bytes copied into `key->payload.data[0]`; debug builds may dump returned blobs.

## `sources/bpf-next/fs/smb/client/cifs_spnego.h`
- Purpose: declarations and message-format definition for CIFS SPNEGO upcalls.
- Important symbols/configuration: `CIFS_SPNEGO_UPCALL_VERSION` is `2`; `struct cifs_spnego_msg` carries version, flags, session-key length, secblob length, and trailing data; exports `cifs_spnego_key_type` and `cifs_get_spnego_key()`.
- Dependencies: keyring types and CIFS session/server types from included headers.
- Integration role: shared contract between kernel CIFS code and the userspace/key payload format expected by SPNEGO helpers.
- Risks: structure layout and version are part of the upcall ABI; callers must interpret trailing `data[]` using the two explicit length fields.
- Study notes: comments make clear the helper is expected to concatenate `SessKey` and `SecBlob` into the flexible payload.

## `sources/bpf-next/fs/smb/client/cifs_swn.c`
- Purpose: Service Witness Notification (SWN) client-side registration, notification handling, and reconnect steering for CIFS.
- Important symbols/configuration: global `idr` plus mutex track `struct cifs_swn_reg`; `cifs_swn_send_register_message()` / `_unregister_message()` build generic-netlink multicast messages with network/share/IP/auth info; `cifs_get_swn_reg()` deduplicates registrations by host/share; `cifs_swn_notify()` handles resource-change and client-move events; `cifs_swn_reconnect()` stores a new destination address, re-registers, and signals reconnect.
- Dependencies: generic netlink, CIFS tree/session/server objects, hostname/share extraction helpers, authentication-type selection, and reconnect signaling.
- Integration role: userspace-assisted HA/failover path. Kernel tracks registrations, userspace witness daemon speaks the witness protocol, and notifications feed back into CIFS reconnect logic.
- Risks: registration lifetime is refcounted and keyed by extracted strings, so parser bugs or case-folding mismatches would duplicate registrations; `cifs_swn_register()` intentionally swallows send failure and relies on later retry; NTLM registration messages may include username/password data in netlink attributes.
- Study notes: client-move handling preserves the old port while swapping destination IP; IP notifications are enabled only for scale-out shares.

## `sources/bpf-next/fs/smb/client/cifs_swn.h`
- Purpose: public SWN interface and compile-time stubs.
- Important symbols/configuration: declares register/unregister/notify/dump/check functions; inline helpers `cifs_swn_set_server_dstaddr()` and `_reset_server_dstaddr()` manage temporary witness-directed destination addresses; non-`CONFIG_CIFS_SWN_UPCALL` builds get no-op stubs.
- Dependencies: CIFS server type and optional `seq_file` exposure through the dump API.
- Integration role: isolates witness-aware call sites from `#ifdef` clutter by centralizing enabled vs disabled behavior.
- Risks: when the feature is disabled, callers still compile but all operations become inert, so behavior differences are purely configuration-driven.
- Study notes: `cifs_swn_set_server_dstaddr()` is a one-shot state transfer from `swn_dstaddr` into `dstaddr`.

## `sources/bpf-next/fs/smb/client/cifs_unicode.c`
- Purpose: charset and UTF-16 conversion layer for CIFS pathnames and names, including SMB-reserved character remapping modes.
- Important symbols/configuration: `cifs_mapchar()` converts one UTF-16 code unit sequence into local charset, with SFM/SFU remap handling and UTF-8 surrogate/IVS fallback; `cifs_from_utf16()` and `cifs_utf16_bytes()` decode server names; `cifs_strtoUTF16()` and `cifsConvertToUTF16()` encode local names for the wire; `cifs_strndup_from_utf16()` / `_to_utf16()` allocate converted copies.
- Dependencies: NLS tables, UTF-8/UTF-16 helpers, remap constants from `cifs_unicode.h`, mount flags via callers, and CIFS debug logging.
- Integration role: path/name translation layer between SMB’s UTF-16LE wire format and Linux local charset expectations, including compatibility mappings for otherwise illegal filename characters.
- Risks: non-UTF8 codepages cannot represent surrogate-pair/IVS paths robustly; unsupported characters degrade to `?`; remapping intentionally avoids slash/backslash due to broader path-building assumptions; end-of-component logic for SFM remapping is subtle and symlink-sensitive.
- Study notes: sizing helpers are conservative because local charset expansion is variable-width; some functions use `strlen(src)` even when a max length exists, so callers must pass properly terminated input.

## `sources/bpf-next/fs/smb/client/cifs_unicode.h`
- Purpose: declarations and constants for CIFS unicode/remap handling.
- Important symbols/configuration: defines SFM remap code points, remap mode constants `NO_MAP_UNI_RSVD`, `SFM_MAP_UNI_RSVD`, `SFU_MAP_UNI_RSVD`, conversion function prototypes, and inline `cifs_remap()` that derives remap mode from `cifs_sb_info` mount flags.
- Dependencies: NLS, UCS2 utilities, CIFS mount-state definitions, and shared CIFS globals.
- Integration role: small public interface that connects mount policy (`CIFS_MOUNT_MAP_SFM_CHR`, `CIFS_MOUNT_MAP_SPECIAL_CHR`) to the conversion implementation in `cifs_unicode.c`.
- Risks: remap choice is mutually exclusive, matching the comment that mixed schemes would break round-tripping of names returned by `readdir`.
- Study notes: this header documents the semantic reason the client chooses only one reserved-character mapping mode at a time.
