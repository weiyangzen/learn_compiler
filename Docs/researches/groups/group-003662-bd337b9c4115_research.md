## `sources/bpf-next/fs/smb/client/inode.c`
- Purpose: core inode/metadata bridge for the SMB client. It converts wire/query results into `struct cifs_fattr`, applies them to VFS inodes, chooses inode/file ops, manages inode lookup/collision handling, and implements large parts of unlink/mkdir/rmdir/rename/getattr/setattr/revalidation.
- Important symbols/config: `cifs_fattr_to_inode()`, `cifs_get_fattr()`, `smb311_posix_info_to_fattr()`, `cifs_open_info_to_fattr()`, `cifs_iget()`, `cifs_root_iget()`, `cifs_revalidate_mapping()`, `cifs_setattr_*()`. Major mount/config branches are `CIFS_MOUNT_SERVER_INUM`, `CIFS_MOUNT_DYNPERM`, `CIFS_MOUNT_CIFS_ACL`, `CIFS_MOUNT_MODE_FROM_SID`, `CIFS_MOUNT_MF_SYMLINKS`, `CIFS_MOUNT_UNX_EMUL`, and `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.
- Dependencies: heavy use of `server->ops`/`tcon->ses->server->ops`, `netfs` and `fscache`, reparse helpers, ACL helpers, cached-dir helpers, and Linux inode/pagecache APIs. Metadata paths differ across legacy Unix extensions, SMB3 POSIX extensions, and generic SMB file info.
- Integration role: this is the central metadata state machine for the client. Query/open/readdir paths funnel into `cifs_fattr`, then `update_inode_info()`/`cifs_fattr_to_inode()`, while VFS operations feed back into server `set_*`, `unlink`, `rename`, and size-changing calls.
- Risks/study notes: many correctness branches hinge on stale-cache avoidance, server inode numbers, delete-pending state, reparse-point parsing, and mode/nlink synthesis. Study the path `cifs_get_inode_info*()` -> `cifs_get_fattr()` -> `cifs_set_fattr_ino()` -> `update_inode_info()` -> `cifs_iget()/cifs_fattr_to_inode()` first, then the invalidation path `cifs_revalidate_dentry_attr()` -> `cifs_revalidate_mapping()`.

## `sources/bpf-next/fs/smb/client/ioctl.c`
- Purpose: VFS `ioctl` dispatcher for SMB-specific controls plus a few generic flag operations.
- Important symbols/config: `cifs_ioctl()`, `cifs_ioctl_query_info()`, `cifs_ioctl_copychunk()`, `smb_mnt_get_fsinfo()`, `cifs_shutdown()`, `cifs_dump_full_key()`. Commands handled include `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `CIFS_QUERY_INFO`, `CIFS_IOC_COPYCHUNK_FILE`, mount/tcon info, snapshot enumeration, notify, shutdown, and key-dump ioctls.
- Dependencies: per-command delegation to `server->ops` hooks (`ioctl_query_info`, `set_integrity`, `enum_snapshots`, `notify`, `set_compression`), user-copy helpers, `mnt_want_write_file()`, and open-file/tlink accessors.
- Integration role: exposes kernel SMB capabilities to userspace tooling without changing the normal VFS path; also surfaces mount/session/share state and administrative controls.
- Risks/study notes: `CIFS_DUMP_KEY`/`CIFS_DUMP_FULL_KEY` are security-sensitive and gated by `CAP_SYS_ADMIN`; review the session lookup/refcount path in `cifs_dump_full_key()`. `cifs_ioctl_copychunk()` explicitly requires source and destination to both be CIFS files by comparing `unlocked_ioctl` to `cifs_ioctl`.

## `sources/bpf-next/fs/smb/client/link.c`
- Purpose: implements hardlink/symlink support, including Minshall+French pseudo-symlinks and SMB reparse/native symlink variants.
- Important symbols/config: `parse_mf_symlink()`, `format_mf_symlink()`, `check_mf_symlink()`, `create_mf_symlink()`, `cifs_hardlink()`, `cifs_symlink()`, plus SMB1/SMB2+ MF helpers (`cifs_query_mf_symlink()`, `smb3_query_mf_symlink()`, etc.). Symlink mode is selected via `cifs_symlink_type()`.
- Dependencies: crypto MD5 for MF checksum validation, protocol-specific open/read/write helpers, `server->ops->create/query_mf_symlink`, Unix extension helpers, and reparse helpers.
- Integration role: metadata code in `inode.c` and `readdir.c` can mark probable MF symlinks, while this file provides the expensive confirmation and creation logic. It also bridges mount policy to actual symlink encoding on the server.
- Risks/study notes: MF symlinks are regular files with a strict fixed-size format, so false positives/validation failures matter. The symlink creation switch mixes legacy Unix extensions, SFU emulation, MF symlinks, and native reparse points; study `cifs_symlink()` alongside `check_mf_symlink()`.

## `sources/bpf-next/fs/smb/client/misc.c`
- Purpose: assorted client-wide infrastructure: xid accounting, session/tcon allocation, request/response buffer pools, oplock/deferred-close coordination, DFS parsing, and reconnect helpers.
- Important symbols/config: `_get_xid()/_free_xid()`, `sesInfoAlloc()/sesInfoFree()`, `tcon_info_alloc()/tconInfoFree()`, `cifs_buf_get()/release()`, `cifs_small_buf_get()/release()`, `cifs_autodisable_serverino()`, `cifs_get_writer()/cifs_put_writer()`, deferred-close helpers, `parse_dfs_referrals()`, `cifs_wait_for_server_reconnect()`.
- Dependencies: mempools, list/rbtree primitives, workqueues, DFS cache/upcall pieces under `CONFIG_CIFS_DFS_UPCALL`, and many global counters/locks from the broader client.
- Integration role: this file provides the plumbing that higher-level paths rely on for lifetime management, buffering, deferred cleanup, and failover/reconnect behavior.
- Risks/study notes: several routines assume external locking discipline (`open_file_lock`, `deferred_lock`, `tc_lock`, `srv_lock`). `cifs_autodisable_serverino()` is operationally important because many metadata paths fall back to generated inode numbers if server inode stability looks unsafe.

## `sources/bpf-next/fs/smb/client/namespace.c`
- Purpose: automount handling for SMB junction/DFS traversal.
- Important symbols/config: `cifs_build_devname()`, `automount_fullpath()`, `fs_context_set_ids()`, `cifs_do_automount()`, `cifs_d_automount()`, and the delayed expiry worker `cifs_expire_automounts()`.
- Dependencies: VFS automount/mount-expiry APIs, `fs_context` duplication/parsing helpers, current SMB mount context (`smb3_fs_context`), and session password sync via `smb3_sync_session_ctx_passwords()`.
- Integration role: when a directory is marked `S_AUTOMOUNT` by metadata/reparse handling, this file builds the submount context and performs the actual follow-up mount.
- Risks/study notes: automount correctness depends on preserving DFS/root-session credentials and reconstructing the right full path, especially for nested DFS mounts where `origin_fullpath` is prepended manually.

## `sources/bpf-next/fs/smb/client/netlink.c`
- Purpose: registers the CIFS generic-netlink family and its SWN notification command/group.
- Important symbols/config: `cifs_genl_policy`, `cifs_genl_ops`, `cifs_genl_mcgrps`, `cifs_genl_family`, `cifs_genl_init()`, `cifs_genl_exit()`. Only visible command is `CIFS_GENL_CMD_SWN_NOTIFY` routed to `cifs_swn_notify`.
- Dependencies: generic netlink core and the CIFS SWN implementation in `cifs_swn.h`.
- Integration role: userspace can subscribe to multicast notifications and send SWN-related netlink messages through this family.
- Risks/study notes: policy validation is mostly attribute-typed and uses relaxed validation flags for the command; actual semantic checking must happen in `cifs_swn_notify()`.

## `sources/bpf-next/fs/smb/client/netlink.h`
- Purpose: minimal header exposing CIFS generic-netlink init/exit and the exported family object.
- Important symbols/config: `extern struct genl_family cifs_genl_family;`, `cifs_genl_init()`, `cifs_genl_exit()`.
- Dependencies: generic-netlink declarations from the includer side.
- Integration role: lets other SMB client units register/unregister or reference the family without pulling in `netlink.c`.
- Risks/study notes: no logic here; usefulness is purely linkage/API surface.

## `sources/bpf-next/fs/smb/client/netmisc.c`
- Purpose: network/address and timestamp conversion helpers, plus DOS-date decoding.
- Important symbols/config: `cifs_convert_address()`, `cifs_set_port()`, `cifs_NTtimeToUnix()`, `cifs_UnixTimeToNT()`, `cnvrtDosUnixTm()`.
- Dependencies: kernel IPv4/IPv6 parsers, endian helpers, and CIFS date/time wire structs.
- Integration role: shared utility layer for path connection setup and SMB/NTFS/DOS timestamp normalization used by metadata parsing elsewhere.
- Risks/study notes: `cifs_convert_address()` accepts IPv6 scope IDs after `%`; DOS time conversion has explicit bounds-clamping and special handling for the year 2100. The 32-bit division path in `cifs_NTtimeToUnix()` is easy to miss.

## `sources/bpf-next/fs/smb/client/nterr.h`
- Purpose: NTSTATUS constant catalog and a small mapping struct used for NT-status to DOS-error translation.
- Important symbols/config: `struct ntstatus_to_dos_err` and a very large set of `NT_STATUS_*`/`NT_ERROR_*` macros, with comments encoding DOS mapping metadata.
- Dependencies: integer typedefs only; this is effectively protocol/constants data.
- Integration role: canonical error namespace for SMB protocol handling and any generated mapping tables such as the referenced `smb1_mapping_table.c`.
- Risks/study notes: comments are semantically significant because they describe mapping-table generation inputs; if constants change, downstream mapping generation can drift.

## `sources/bpf-next/fs/smb/client/ntlmssp.h`
- Purpose: NTLMSSP protocol constants, flags, AV-pair IDs, and packed wire-structure layouts for negotiate/challenge/authenticate messages.
- Important symbols/config: negotiate flags like `NTLMSSP_NEGOTIATE_SIGN`, `NTLMSSP_NEGOTIATE_SEAL`, `NTLMSSP_NEGOTIATE_EXTENDED_SEC`, structure types `SECURITY_BUFFER`, `NEGOTIATE_MESSAGE`, `CHALLENGE_MESSAGE`, `AUTHENTICATE_MESSAGE`, `struct ntlmssp_version`, and builder/decoder prototypes at the end.
- Dependencies: little-endian integer types, `CIFS_CRYPTO_KEY_SIZE`, and session/server types referenced by the prototypes.
- Integration role: defines the ABI/wire contract for NTLMSSP authentication paths implemented elsewhere.
- Risks/study notes: all message structs are `__packed`, so field layout is part of the wire ABI. The file contains both older typedef-style names and newer struct names for negotiate messages; keep track of which builders use which layout.

## `sources/bpf-next/fs/smb/client/readdir.c`
- Purpose: directory enumeration implementation, including search-session management, parsing of multiple SMB directory info levels, dcache priming, and optional cached-dirent replay.
- Important symbols/config: `cifs_readdir()`, `initiate_cifs_search()`, `find_cifs_entry()`, `cifs_filldir()`, `cifs_prime_dcache()`, `cifs_fill_common_info()`, `cifs_posix_to_fattr()`, and the `cifs_dirent` helpers for each info level. `UNICODE_NAME_MAX` bounds UTF-16 to UTF-8 expansion scratch space.
- Dependencies: `server->ops->query_dir_first/query_dir_next`, cached-dir support (`open_cached_dir`, `cached_fid`), metadata conversion helpers from `inode.c`/`link.c`/reparse code, and VFS `dir_emit*`.
- Integration role: feeds lookup and metadata caches during enumeration. It can synthesize `cifs_fattr` from directory entries, pre-populate dentries/inodes, and populate the per-directory cache for later replay.
- Risks/study notes: correctness depends on resume-key bookkeeping, handling of `.`/`..`, variable-length entry parsing, and the distinction between server inode numbers and generated `iunique()` values. The most useful flow to trace is `cifs_readdir()` -> `find_cifs_entry()` -> `cifs_filldir()` -> `cifs_prime_dcache()`.
