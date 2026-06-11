## `sources/bpf-next/fs/smb/server/smb_common.c`
- Purpose: shared SMB server glue for dialect negotiation, request classification, SMB1 fallback handling, directory `"."/".."` enumeration, 8.3 shortname mangling, share-mode conflict checks, credential override, and generic access-mask expansion.
- Important symbols: `smb1_protos`/`smb2_protos` map internal protocol enums to wire names/IDs; `ksmbd_verify_smb_message()` distinguishes SMB2 vs SMB1 negotiate; `ksmbd_lookup_dialect_by_name()`/`_by_id()` implement negotiate selection; `ksmbd_smb_negotiate_common()` upgrades SMB1 negotiate into SMB2 when possible; `ksmbd_extract_shortname()` generates mangled DOS names; `ksmbd_smb_check_shared_mode()` enforces Windows share semantics; `__ksmbd_override_fsids()` swaps `fsuid`/`fsgid` and supplemental groups for VFS access.
- Dependencies: relies on wire structs from `smb1pdu`/`smb2pdu`, global `server_conf`, connection/session/share objects, VFS attribute helper `ksmbd_vfs_fill_dentry_attrs()`, Unicode conversion `smbConvertToUTF16()`, and credential helpers from the kernel.
- Integration role: central utility layer used by transport/connection/request paths before dispatch, by directory query code for synthetic entries, and by VFS/open paths for access/share validation and impersonation.
- Risks: protocol parsing is length-sensitive and split across SMB1/SMB2 branches; `supported_protocol()` treats `SMB2X_PROT` specially and is easy to misread; shortname checksum/mangling intentionally differs from Windows; `set_smb1_rsp_status()` suppresses responses instead of encoding SMB1 status; share-mode logic has subtle stream-vs-file exceptions.
- Study notes: trace `ksmbd_smb_negotiate_common()` into SMB2 server init; compare `FILE_GENERIC_*` mapping here with ACL code and open-path access checks; review how `work->saved_cred` is paired with `ksmbd_revert_fsids()`.

## `sources/bpf-next/fs/smb/server/smb_common.h`
- Purpose: common ksmbd SMB protocol definitions and cross-module interfaces.
- Important symbols/configuration: protocol enum values `SMB1_PROT`..`SMB311_PROT`; generic access flag expansions like `GENERIC_READ_FLAGS`; SMB1 negotiate/header constants; packed response/data structs such as `smb_negotiate_rsp`, `file_names_info`, `file_id_both_directory_info`; vtable types `smb_version_ops` and `smb_version_cmds`.
- Dependencies: imports shared SMB wire headers from `../common/*`, server-local `smb2pdu.h`, and kernel types.
- Integration role: the main header tying negotiate/version dispatch, access-mask handling, directory info packing, and helper APIs together across server modules.
- Risks: mixes protocol constants, wire layouts, and behavior contracts in one header; several callbacks in `smb_version_ops` are optional depending on negotiated version, so callers must know which are valid.
- Study notes: this is the quickest map for what `smb_common.c` exports and how SMB1/2 server backends plug into `conn->ops`/`conn->cmds`.

## `sources/bpf-next/fs/smb/server/smbacl.c`
- Purpose: converts between Windows security descriptors/DACLs and Linux uid/gid/mode/POSIX ACL state, and handles inherited ACL propagation and DACL-based permission checks.
- Important symbols: hard-coded well-known SIDs (`sid_everyone`, `creator_owner`, `sid_unix_*`, `sid_unix_NFS_*`); `compare_sids()`, `id_to_sid()`, `sid_to_id()` for identity translation; `parse_sec_desc()`/`build_sec_desc()` for NTSD decode/encode; `parse_dacl()` and `set_ntacl_dacl()` for DACL translation; `smb_inherit_dacl()` for inheritance; `smb_check_perm_dacl()` for runtime access evaluation; `set_info_sec()` applies owner/mode/POSIX ACL/xattr changes.
- Dependencies: uses `server_conf.domain_sid`, VFS SD xattr helpers, POSIX ACL APIs, mount idmapping translation, generic access mapping from `smb_common.c`, and share config flags for NTACL storage.
- Integration role: sits between SMB security info requests and Linux filesystem metadata, enabling Samba-compatible NTACL xattrs while still honoring POSIX ACLs and idmapped mounts.
- Risks: parsing is highly bounds-sensitive and must defend against malformed ACE/SID counts and offsets; owner/group/everyone ACE folding into mode bits can lose Windows semantics; default ACL synthesis for directories is subtle; `smb_check_perm_dacl()` mixes WinACL, maximal-access expansion, and POSIX ACL fallback.
- Study notes: follow `parse_sec_desc()` -> `parse_dacl()` for inbound ACLs and `build_sec_desc()` -> `set_mode_dacl()` / `set_ntacl_dacl()` for outbound ones; inheritance handling is worth comparing against Windows rules around `INHERIT_ONLY_ACE` and `NO_PROPAGATE_INHERIT_ACE`.

## `sources/bpf-next/fs/smb/server/smbacl.h`
- Purpose: declarations and shared structs for SMB ACL/security-descriptor translation.
- Important symbols/configuration: SD control flag macros (`DACL_PRESENT`, `SELF_RELATIVE`, `DACL_AUTO_INHERITED`, etc.); `struct smb_fattr` as the intermediate Linux-facing security container; `struct posix_acl_state` and related helper arrays; inline idmap-aware translators `posix_acl_uid_translate()` and `posix_acl_gid_translate()`.
- Dependencies: depends on common SMB ACL wire definitions, Linux POSIX ACL APIs, mount idmapping, and tree connect types.
- Integration role: defines the conversion contract used by `smbacl.c`, VFS xattr code, and any caller constructing or applying NT security descriptors.
- Risks: `smb_fattr` carries both Unix mode and POSIX ACL pointers, so callers must release `cf_acls`/`cf_dacls`; SD flag values must stay wire-compatible.
- Study notes: read alongside `smbacl.c` and `xattr.h`; the inline translators explain how idmapped mounts affect ACL user/group IDs.

## `sources/bpf-next/fs/smb/server/smbfsctl.h`
- Purpose: constant definitions for SMB/CIFS FSCTL/ioctl operation codes and a few reparse tags.
- Important symbols/configuration: operation numbers for referrals, oplock requests, copychunk, sparse/zero-data, negotiate validation, network-interface queries, and pipe operations; WSL-specific reparse tags like `IO_REPARSE_TAG_LX_SYMLINK_LE`.
- Dependencies: no code dependencies beyond endian helpers used in the `_LE` tag constants.
- Integration role: shared numeric ABI surface for FSCTL request decoding/encoding elsewhere in ksmbd.
- Risks: header is declarative only; correctness depends entirely on these values matching protocol specs.
- Study notes: use as an opcode lookup table when tracing FSCTL handling in other files.

## `sources/bpf-next/fs/smb/server/stats.h`
- Purpose: lightweight per-CPU statistics interface for procfs-visible server counters.
- Important symbols/configuration: counter enum layout, especially request-command slots `KSMBD_COUNTER_FIRST_REQ`..`LAST_REQ`; `struct ksmbd_counters`; inline increment/add/sub/sum helpers; `KSMBD_COUNTER_MAX_REQS` fixed at 19.
- Dependencies: conditional on `CONFIG_PROC_FS`; requires `percpu_counter` support and an external `ksmbd_counters` definition.
- Integration role: lets hot paths such as VFS read/write and request dispatch update stats with near-zero branching cost, while compiling to no-ops without procfs support.
- Risks: command counting silently drops commands `>= 19`; consumers must keep enum layout aligned with procfs presentation.
- Study notes: useful for spotting what the project considers core operational metrics: sessions, tree connections, request volume, and transferred bytes.

## `sources/bpf-next/fs/smb/server/transport_ipc.c`
- Purpose: generic-netlink IPC bridge between the kernel ksmbd server and the userspace management daemon.
- Important symbols: `ksmbd_genl_family`/`ksmbd_genl_ops` define the netlink ABI; `ipc_msg_table` tracks in-flight request handles waiting for responses; `ipc_server_config_on_startup()` loads server configuration from userspace; `ipc_msg_send_request()` performs synchronous request/response exchange with timeout; high-level request helpers cover login, share config, tree connect, SPNEGO, and RPC operations; delayed `ipc_timer_work` sends heartbeats and resets the server if the daemon stops responding.
- Dependencies: generic netlink, `server_conf`, ID allocation via `ksmbd_ida`, transport setup helpers, share/session/tree/user structs, SMB protocol sizing helpers, and startup callbacks like `server_queue_ctrl_init_work()`.
- Integration role: control plane for authentication, share lookup, configuration loading, and RPC proxying; without it, the kernel server cannot resolve users/shares or maintain liveness with userspace.
- Risks: request validation depends on message-specific size checks in `ipc_validate_msg()`; response matching assumes `response_type == request_type + 1`; synchronous waits can fail due to timeout or type mismatch; reconnect logic deliberately replaces an old daemon after failed heartbeat.
- Study notes: map the event enum to request helpers; startup path is especially important because it sets protocol bounds, interface bindings, credit limits, and IPC timeout semantics.

## `sources/bpf-next/fs/smb/server/transport_ipc.h`
- Purpose: public interface for the IPC transport layer.
- Important symbols: request helpers for login/share/tree/SPNEGO/RPC, lifecycle hooks `ksmbd_ipc_init()`, `ksmbd_ipc_release()`, `ksmbd_ipc_soft_reset()`, and `KSMBD_IPC_MAX_PAYLOAD`.
- Dependencies: forward declarations for session/share/tree structs and IPC response structs defined elsewhere.
- Integration role: keeps higher-level server code decoupled from generic-netlink internals.
- Risks: several APIs return heap-allocated response buffers owned by callers; payload size limit is fixed at 4096.
- Study notes: use this header to identify every kernel-to-userspace dependency edge.

## `sources/bpf-next/fs/smb/server/transport_rdma.c`
- Purpose: SMB Direct/RDMA transport implementation and listener lifecycle.
- Important symbols/configuration: configurable initial transport parameters such as `smb_direct_receive_credit_max`, `smb_direct_max_send_size`, `smb_direct_max_read_write_size`; `struct smb_direct_transport` wraps `ksmbd_transport`; `alloc_transport()` creates a `ksmbd_conn`; transport ops implement stream I/O and RDMA read/write via `smbdirect_*`; `smb_direct_listen()` binds listeners on port 445 for IB/RoCE and 5445 for iWARP.
- Dependencies: `linux/smbdirect` APIs, connection allocation/handler loop, global connection table, server defaults from `transport_rdma.h`, and shared debug infrastructure.
- Integration role: data-plane alternative to TCP, exposing the same `ksmbd_transport_ops` abstraction to connection handling while using SMB Direct semantics underneath.
- Risks: transport parameter negotiation must stay within spec and device limits; listener setup is split by RDMA technology via port flags; freeing is two-stage (`shutdown` vs `release`); only RDMA connections use `get_smbd_max_read_write_size()`.
- Study notes: start with `ksmbd_rdma_init()` then `smb_direct_listen()` and `smb_direct_new_connection()`; compare its ops table with TCP to see the transport abstraction boundary.

## `sources/bpf-next/fs/smb/server/transport_rdma.h`
- Purpose: compile-time RDMA transport interface and SMB Direct I/O size limits.
- Important symbols/configuration: `SMBD_DEFAULT_IOSIZE`, min/max I/O sizes; feature-gated APIs under `CONFIG_SMB_SERVER_SMBDIRECT`; fallback inline stubs when RDMA is disabled.
- Dependencies: includes `linux/smbdirect.h` and references `struct net_device` / `struct ksmbd_transport`.
- Integration role: isolates RDMA callers from config differences and centralizes transport-wide I/O bounds.
- Risks: callers must tolerate stubbed `0`/`false` returns when RDMA support is not built.
- Study notes: the header shows that SMB Direct is optional server functionality, not a mandatory transport path.

## `sources/bpf-next/fs/smb/server/transport_tcp.c`
- Purpose: TCP listener, accept loop, per-interface binding, and socket-backed `ksmbd_transport` implementation.
- Important symbols/configuration: `struct interface` tracks bound netdev listeners and state; `struct tcp_transport` wraps socket and reusable iovec storage; `ksmbd_kthread_fn()` accepts connections and enforces `server_conf.max_connections` and `max_ip_connections`; `create_socket()` binds IPv6 dual-stack or falls back to IPv4, optionally with `SO_BINDTODEVICE`; `ksmbd_tcp_readv()` handles partial reads/retries/freezer interaction; notifier `ksmbd_netdev_event()` reacts to interface up/down events.
- Dependencies: kernel socket APIs, global `conn_list`, `ksmbd_conn_handler_loop`, share/server config, auth/connection headers, and transport abstraction types.
- Integration role: primary network ingress for SMB over TCP, turning accepted sockets into `ksmbd_conn` workers and tracking interface-specific listeners.
- Risks: interface binding behavior depends on startup-provided interface list vs `bind_additional_ifaces`; accept loop uses destination address fields for per-IP connection limiting; teardown must coordinate socket shutdown and kthread stop cleanly.
- Study notes: follow `ksmbd_tcp_set_interfaces()` -> notifier events -> `create_socket()` -> `ksmbd_tcp_new_connection()`; compare TCP read retry semantics with RDMA’s direct message APIs.

## `sources/bpf-next/fs/smb/server/transport_tcp.h`
- Purpose: external declarations for TCP transport lifecycle and interface management.
- Important symbols: `ksmbd_tcp_set_interfaces()`, `ksmbd_find_netdev_name_iface_list()`, `ksmbd_tcp_init()`, `ksmbd_tcp_destroy()`.
- Dependencies: forward declaration usage for `struct ksmbd_transport` and internal `struct interface`.
- Integration role: minimal surface consumed by startup/config and server init code.
- Risks: declares `ksmbd_free_transport()` but the implementation shown is `ksmbd_tcp_free_transport()`, so another declaration or macro may exist elsewhere; this is worth verifying in the broader tree.
- Study notes: use with `transport_tcp.c` to understand what parts are intentionally public.

## `sources/bpf-next/fs/smb/server/unicode.c`
- Purpose: SMB filename/string conversion between local codepages and UTF-16LE wire format, including limited reserved-character remapping and UTF-8 surrogate handling.
- Important symbols: `cifs_mapchar()` converts a single UTF-16 code unit or surrogate sequence into the target charset; `smb_utf16_bytes()` precomputes converted size; `smb_from_utf16()` converts inbound UTF-16 safely into caller buffers; `smb_strtoUTF16()` and `smbConvertToUTF16()` handle outbound conversion; `smb_strndup_from_utf16()` allocates decoded strings.
- Dependencies: kernel NLS tables, UTF conversion helpers, unaligned access helpers, and SMB reserved-character constants from common headers.
- Integration role: core string codec used across path parsing, shortname generation, and wire<->VFS name translation.
- Risks: character remapping is intentionally partial, especially around slash/backslash; UTF-8 fallback logic handles surrogate/IVS cases manually and is easy to break; return lengths mix character counts and byte counts depending on function.
- Study notes: distinguish the non-mapped fast path from the `mapchars` path; the comments explain why some Windows-illegal characters are remapped but separators are not.

## `sources/bpf-next/fs/smb/server/unicode.h`
- Purpose: declarations for SMB Unicode/codepage conversion helpers.
- Important symbols: `smb_strtoUTF16()`, `smb_strndup_from_utf16()`, `smbConvertToUTF16()`, and declared-but-not-shown `ksmbd_extract_sharename()`.
- Dependencies: NLS, kernel Unicode support, and UCS-2 helper tables.
- Integration role: common header for path and filename conversion across ksmbd modules.
- Risks: `ksmbd_extract_sharename()` is declared here but not visible in this subset, so callers need external context.
- Study notes: pair with `unicode.c`; this header mostly defines the API boundary.

## `sources/bpf-next/fs/smb/server/vfs.c`
- Purpose: VFS adaptation layer for ksmbd file, directory, xattr, ACL, DOS-attribute, path lookup, sparse/zeroing, copychunk, and directory entry attribute operations.
- Important symbols: path helpers `ksmbd_vfs_kern_path*()` and `ksmbd_vfs_kern_path_create()`; basic file ops `ksmbd_vfs_create/mkdir/read/write/fsync/remove/link/rename/truncate`; lock conflict helper `check_lock_range()`; xattr helpers `ksmbd_vfs_getxattr/setxattr/listxattr/remove_xattr`; NTACL and DOS attribute xattr encode/decode helpers; `ksmbd_vfs_copy_file_ranges()` for server-side copy; `ksmbd_vfs_fill_dentry_attrs()`/`ksmbd_vfs_init_kstat()` for query responses.
- Dependencies: Linux VFS/syscall-like helpers, oplock code, file cache, ACL translation, NDR encode/decode, stats counters, Unicode-aware caseless lookup, and share config flags for crossmnt / DOS attrs / NTACL behavior.
- Integration role: this is the main bridge from SMB semantics to Linux filesystem operations, including identity override flows from `smb_common.c` and metadata persistence via xattrs compatible with Samba.
- Risks: many paths are sensitive to mount idmaps, share flags, and stream-vs-regular file differences; case-insensitive lookup is implemented by directory scan fallback; xattr-backed alternate streams are capped by `XATTR_SIZE_MAX`; NTACL xattr validation depends on SHA-256 hashes of both security descriptor and POSIX ACL material.
- Study notes: split the file mentally into path lookup, data I/O, metadata/xattr, and ACL/SD helpers; `ksmbd_vfs_copy_file_ranges()` and `ksmbd_vfs_get_sd_xattr()` are especially protocol-visible.

## `sources/bpf-next/fs/smb/server/vfs.h`
- Purpose: exported VFS helper API and shared structs for directory enumeration and file metadata formatting.
- Important symbols/configuration: stream type enum `DATA_STREAM`/`DIR_STREAM`; create-option constants; `struct ksmbd_dir_info`, `struct ksmbd_readdir_data`, and `struct ksmbd_kstat`; prototypes for all major VFS, xattr, ACL, SD, and path helpers.
- Dependencies: Linux file/path/ACL/unicode headers plus local ACL/xattr definitions.
- Integration role: central contract between SMB command handlers and the filesystem adaptation layer.
- Risks: many helpers assume callers understand ownership/lifetime rules for returned buffers, `struct path`, and ACL pointers.
- Study notes: useful as a map of VFS capabilities that SMB create/query/setinfo handlers can invoke.

## `sources/bpf-next/fs/smb/server/vfs_cache.c`
- Purpose: caches and manages open files/inodes, volatile/persistent file IDs, delete-on-close state, durable handle preservation/reconnect, and procfs visibility of open files.
- Important symbols: inode hash table and `struct ksmbd_inode`; global/session file tables using `idr`; `ksmbd_open_fd()` allocates `ksmbd_file` and IDs; lookup helpers `ksmbd_lookup_fd_*()` and `ksmbd_lookup_durable_fd()`; close paths `ksmbd_close_fd()`, `ksmbd_fd_put()`, `__ksmbd_close_fd()`; teardown walker `__close_file_table_ids()`; durable-handle scavenger thread; owner-binding helpers `ksmbd_vfs_copy_durable_owner()` and `ksmbd_vfs_compare_durable_owner()` for reconnect security-context checks.
- Dependencies: VFS helpers, oplock machinery, share/session/user structures, connection refs, server durable-handle config flags, procfs utility functions, and kernel `idr`/kthread/freezer infrastructure.
- Integration role: lifetime authority for ksmbd file handles. It ties together per-session lookup, global durable-handle lookup, inode-level sharing/delete state, and connection statistics.
- Risks: concurrency is intricate around `f_state`, `refcount`, `volatile_id`, and `conn` ownership; durable handle preservation deliberately unpublishes session IDs before mutating `fp`; delayed final close can happen from unrelated walkers; delete-on-close interacts with inode hash lifetime and xattr-backed streams.
- Study notes: key state machine is `FP_NEW -> FP_INITED -> FP_CLOSED`; study `session_fd_check()` and `ksmbd_reopen_durable_fd()` together for reconnect semantics; comments in this file are unusually informative and document race handling directly.

## `sources/bpf-next/fs/smb/server/vfs_cache.h`
- Purpose: declarations and core structs for ksmbd open-file/inode caching.
- Important symbols/configuration: Windows generic permission constants; `struct ksmbd_lock`, `stream`, `ksmbd_inode`, `durable_owner`, and `ksmbd_file`; file state enum `FP_NEW/FP_INITED/FP_CLOSED`; helpers `has_file_id()` and `ksmbd_stream_fd()`.
- Dependencies: VFS helpers, share config, workqueue/idr/kernel sync primitives.
- Integration role: shared data-model header for open-file tracking across VFS, oplock, SMB command, and durable-handle code.
- Risks: `ksmbd_file` mixes transport/session state, locking state, reconnect metadata, stream state, and directory enumeration scratch space, so partial initialization bugs are easy to introduce.
- Study notes: read this before `vfs_cache.c`; it gives the object model for almost every file-operation path in ksmbd.

## `sources/bpf-next/fs/smb/server/xattr.h`
- Purpose: on-disk/xattr metadata schema definitions used to emulate Windows semantics and interoperate with Samba.
- Important symbols/configuration: `xattr_dos_attrib` for DOS attrs and timestamps; POSIX ACL hash model `xattr_smb_acl` and `xattr_acl_entry`; `xattr_ntacl` containing encoded NT security descriptor plus SHA-256 hashes; xattr names `XATTR_NAME_DOS_ATTRIBUTE`, `XATTR_NAME_STREAM`, `XATTR_NAME_SD`.
- Dependencies: depends on Linux xattr namespace prefixes and fixed-size hash assumptions.
- Integration role: schema contract consumed by VFS NDR encoding/decoding and alternate-stream/NTACL persistence code.
- Risks: compatibility claims with Samba mean layout changes are effectively on-disk ABI changes; `XATTR_SD_HASH_SIZE` is 64 even though SHA-256 is 32 bytes, so external encode/decode behavior should be checked rather than assumed from the constant alone.
- Study notes: this header explains why ksmbd stores Windows metadata in xattrs instead of only in inode mode bits.

## `sources/bpf-next/fs/smb/smbdirect/Kconfig`
- Purpose: Kconfig entry for the reusable `smbdirect` transport support library.
- Important symbols/configuration: `config SMBDIRECT`, default `n`, depends on InfiniBand core and address translation, requires modular compatibility when `INFINIBAND` is built-in, selects `SG_POOL`.
- Dependencies: build-time only; couples SMB Direct support to RDMA subsystem availability.
- Integration role: upstream build gate for the library used by `transport_rdma.c`.
- Risks: dependency `m || INFINIBAND=y` constrains how it can be built relative to the RDMA stack.
- Study notes: separate from ksmbd’s own RDMA config gate; this controls the lower-level transport library.

## `sources/bpf-next/fs/smb/smbdirect/Makefile`
- Purpose: build manifest for the `smbdirect` library objects.
- Important symbols/configuration: produces `smbdirect.o` from `socket.o`, `connection.o`, `mr.o`, `rw.o`, `debug.o`, `connect.o`, `listen.o`, `accept.o`, `devices.o`, and `main.o`.
- Dependencies: conditioned on `CONFIG_SMBDIRECT`.
- Integration role: shows that SMB Direct support is factored as a standalone subsystem reused by the server transport wrapper.
- Risks: object ordering can matter for init/exports only if the subsystem relies on link-time arrangement, but nothing visible here suggests special handling.
- Study notes: use this file to identify which lower-level RDMA components exist outside the ksmbd server subtree.
