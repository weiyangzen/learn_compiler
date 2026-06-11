## `sources/bpf-next/fs/smb/client/cifsacl.c`
- Purpose: CIFS/SMB ACL translation layer between Windows security descriptors/SIDs/ACEs and Linux ownership, mode bits, and optional POSIX ACL interfaces.
- Important symbols: `sid_to_id()`, `id_to_sid()`, `parse_sec_desc()`, `build_sec_desc()`, `parse_dacl()`, `set_chmod_dacl()`, `cifs_acl_to_fattr()`, `id_mode_to_cifs_acl()`, plus well-known SID constants for `everyone`, `authusers`, Unix-mapped users/groups, and NFS-style mode/user/group SIDs.
- Dependencies/config: uses Linux keyrings via custom `cifs.idmap` key type for SID<->uid/gid upcalls, CIFS mount flags such as `CIFS_MOUNT_UID_FROM_ACL` and `CIFS_MOUNT_MODE_FROM_SID`, and legacy POSIX ACL paths gated by `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` and `CONFIG_CIFS_POSIX`.
- Integration role: sits on inode attribute fill/set paths, retrieving ACLs through `server->ops->{get_acl,get_acl_by_fid,set_acl}` and converting server security descriptors into `struct cifs_fattr` or back into wire-format NT security descriptors.
- Risks/study notes: this file is heavy on bounds-sensitive pointer arithmetic and mixed on-wire/native endianness; malformed ACL defense is concentrated in `validate_dacl()` and `dacl_offset_valid()`. `sid_to_id()` intentionally falls back to mount default uid/gid on mapping failure, so ownership errors may degrade silently rather than fail hard.

## `sources/bpf-next/fs/smb/client/cifsacl.h`
- Purpose: local ACL definitions supplementing common SMB ACL structs with CIFS-specific masks, length constants, and SMB3 security descriptor wire-layout helpers.
- Important symbols: `ACL_OWNER_MASK`, `ACL_GROUP_MASK`, `ACL_EVERYONE_MASK`, `DEFAULT_SEC_DESC_LEN`, `struct smb3_sd`, `struct smb3_acl`, `struct owner_sid`, `MIN_SID_LEN`, `MIN_SEC_DESC_LEN`.
- Dependencies/config: includes `../common/smbacl.h`; the CamelCase SMB3 structs are explicitly aligned to MS-DTYP/MS-SMB2 field naming and wire format.
- Integration role: shared type/constant layer for ACL build/parse code in `cifsacl.c`, especially for minimum/estimated buffer sizing and special owner/group SID encoding.
- Risks/study notes: `DEFAULT_SEC_DESC_LEN` assumes a compact descriptor shape and is only a floor, not a proof of sufficiency for arbitrary ACL rewrites; `owner_sid` encodes only the 3-subauthority NFS-style special SID case.

## `sources/bpf-next/fs/smb/client/cifsencrypt.c`
- Purpose: implements hashing/signing helpers and NTLMv2 authentication material generation for CIFS/SMB session setup.
- Important symbols: `__cifs_calc_signature()`, `cifs_sig_iter()`, `build_avpair_blob()`, `find_next_av()`, `find_av_name()`, `find_timestamp()`, `calc_ntlmv2_hash()`, `setup_ntlmv2_rsp()`, `calc_seckey()`, `cifs_crypto_secmech_release()`.
- Dependencies/config: uses kernel crypto APIs for MD5, HMAC-SHA256, AES-CMAC, ARC4, AEAD; behavior depends on `server->negflavor`, `ses->auth_key`, `ses->ntlmssp`, and `fips_enabled`.
- Integration role: feeds request signing and NTLM session setup, including parsing server AV pairs from NTLMSSP challenge blobs and constructing the client NTLMv2 response plus session key.
- Risks/study notes: authentication blob ownership is subtle because `set_auth_key_response()` replaces `ses->auth_key.response`; callers must track old buffers (`tiblob`) carefully. FIPS mode disables NTLMv2/RC4-based flows, so error paths here are operationally significant for mount negotiation.

## `sources/bpf-next/fs/smb/client/cifsfs.c`
- Purpose: main CIFS/SMB3 VFS module implementation for superblock setup, mount/unmount, inode/file op tables, module parameters, caches, workqueues, and module init/exit.
- Important symbols: globals like `enable_oplocks`, `global_secflags`, `CIFSMaxBufSize`; lifecycle functions `cifs_read_super()`, `cifs_kill_sb()`, `cifs_smb3_do_mount()`, `init_cifs()`, `exit_cifs()`; operation tables `cifs_super_ops`, `cifs_*_inode_ops`, `cifs_*_file_ops`.
- Dependencies/config: ties together VFS, netfs, fscache, DFS/SWN upcalls, SPNEGO, idmap, workqueues, and per-dialect `server->ops`; many paths are feature-gated with `CONFIG_CIFS_*`.
- Integration role: this is the subsystem entry point that registers `cifs` and `smb3` filesystems, creates slabs/mempools/workqueues, selects mount behavior, and wires VFS operations to lower CIFS protocol code.
- Risks/study notes: mount reuse and teardown are stateful and cross-linked through `cifs_sb`, `tcon_link`, and cached directory/file state, so ordering matters. The copy/remap helpers also enforce cache invalidation and remote EOF updates; those are worth studying for coherency guarantees and failure recovery.

## `sources/bpf-next/fs/smb/client/cifsfs.h`
- Purpose: public local header for CIFS VFS-facing declarations, inode/file op exports, and small utility helpers.
- Important symbols: `cifs_uniqueid_to_ino_t()`, `cifs_set_time()/cifs_get_time()`, declarations for inode ops, file ops, mount entrypoint `cifs_smb3_do_mount()`, temp/silly rename prefixes, and version constants `SMB3_PRODUCT_BUILD` / `CIFS_VERSION`.
- Dependencies/config: depends on VFS types plus symbols defined across the client subtree; `CONFIG_CIFS_XATTR` and `CONFIG_CIFS_NFSD_EXPORT` gate some declarations/macros.
- Integration role: thin API surface between `cifsfs.c` and the rest of the client implementation, especially for VFS registration and cross-file symbol sharing.
- Risks/study notes: mostly declarative; the only real logic is inode-number squashing on 32-bit via `hash_64()`, which means inode identity is lossy on narrow `ino_t`.

## `sources/bpf-next/fs/smb/client/cifsglob.h`
- Purpose: central internal data-model header for the CIFS client, defining global constants, state enums, per-server/session/tree/file/inode structs, operation vectors, flags, and helper inlines.
- Important symbols: `struct smb_version_operations`, `struct TCP_Server_Info`, `struct cifs_ses`, `struct cifs_tcon`, `struct cifsFileInfo`, `struct cifsInodeInfo`, `struct cifs_fattr`, request/mid structs, mount/security/cache flag macros, and lock-order documentation.
- Dependencies/config: aggregates common SMB headers, mount UAPI, ACL definitions, netfs/fscache types, dialect-specific protocol headers, and many `CONFIG_CIFS_*` conditionals.
- Integration role: this is the core ABI inside the client subtree; virtually every `.c` file depends on these structs and callbacks to connect VFS operations, transport, authentication, caching, reconnect, and dialect-specific behavior.
- Risks/study notes: `struct smb_version_operations` is the architectural seam for SMB1/2/3 specialization. The large number of bitflags, refcounts, and locks makes the lock-order comment block especially important; it is effectively part of the implementation contract.

## `sources/bpf-next/fs/smb/client/cifspdu.h`
- Purpose: placeholder header for CIFS PDU definitions.
- Important symbols: none beyond the include guard.
- Dependencies/config: none visible.
- Integration role: currently no implementation role in this subset; likely retained for compatibility or future separation.
- Risks/study notes: empty header suggests dead/legacy include surface rather than active logic.

## `sources/bpf-next/fs/smb/client/cifsproto.h`
- Purpose: prototype hub for cross-file CIFS client functions plus several tracing/error/helper macros and small inlines.
- Important symbols: `get_xid()/free_xid()`, ACL/idmap/auth prototypes, mount/session/reconnect helpers, I/O helpers, DFS helpers, `cifs_create_options()`, `smb_EIO*()` wrappers, and buffer/path utilities.
- Dependencies/config: includes `cifsglob.h`, tracing, DFS cache under `CONFIG_CIFS_DFS_UPCALL`, and SMB1 protocol declarations.
- Integration role: binds the subsystem together at compile time; many major flows in `cifsfs.c`, `cifsacl.c`, and `cifsencrypt.c` call through declarations here.
- Risks/study notes: `free_xid()` assumes a local `rc` variable in scope, so it is a context-sensitive macro rather than a normal function. The header also exposes many internal APIs, so dependency sprawl is high.

## `sources/bpf-next/fs/smb/client/cifsroot.c`
- Purpose: early-boot root filesystem support for mounting a CIFS root via `cifsroot=` kernel command line.
- Important symbols: `DEFAULT_MNT_OPTS`, `cifs_root_setup()`, `parse_srvaddr()`, `cifs_root_data()`, and the `__setup("cifsroot=", ...)` registration.
- Dependencies/config: uses boot/rootfs kernel facilities and `root_server_addr`; parsing is explicitly IPv4-only in current code.
- Integration role: converts kernel boot parameters into a root UNC path and mount options string for later rootfs mount handling.
- Risks/study notes: defaults still force `vers=1.0`, which is legacy/insecure relative to the rest of the client. Address parsing is intentionally minimal and strips only digits/dots, so hostname and IPv6 root mounts are not supported by this path.
