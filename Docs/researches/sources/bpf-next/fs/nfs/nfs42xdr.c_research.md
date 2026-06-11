# Research: sources/bpf-next/fs/nfs/nfs42xdr.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs42xdr.c`
Purpose: NFSv4.2 wire-format definitions and encode/decode routines for the operations used by `nfs42proc.c`. Despite the `.c` suffix, it is structured like an include-time implementation unit guarded by `__LINUX_FS_NFS_NFS4_2XDR_H`.

Important symbols/configuration:
- Size macros such as `encode_copy_maxsz`, `NFS4_enc_*_sz`, `decode_*_maxsz`; these size compound RPC buffers.
- Exported overhead constants `nfs42_maxsetxattr_overhead`, `nfs42_maxgetxattr_overhead`, `nfs42_maxlistxattrs_overhead`; `nfs4client.c` uses them to clamp negotiated xattr sizes.
- Encoders/decoders for major v4.2 ops: `encode_copy`, `decode_copy`, `encode_listxattrs`, `decode_listxattrs`, `encode_clone`, `decode_getxattr`, etc.
- `decode_read_plus` and segment helpers implement `READ_PLUS` sparse-data decoding.

Dependencies:
- `nfs42.h` type definitions.
- Common NFSv4 XDR helpers: compound header encoding, `encode_putfh`, `decode_sequence`, `xdr_stream_*`, page-reply setup.
- Kernel xattr constants (`XATTR_NAME_MAX`, `XATTR_LIST_MAX`) and RPC size constants.

Integration role: this file defines the ABI-facing on-the-wire contract for the NFSv4.2 client. Procedure implementations in `nfs42proc.c` depend on these layouts matching server expectations exactly.

Risks:
- Size calculations are correctness-critical; underestimation can corrupt RPC assembly, overestimation wastes negotiated channel room.
- Reply-page decoding must match the exact server payload layout, especially for `GETXATTR`, `LISTXATTRS`, and `READ_PLUS`.
- `LISTXATTRS` has several special errno translations (`-ETOOSMALL` -> `-ERANGE`, `-ENODATA` -> empty success), which are easy to miss when reasoning about user-visible behavior.

Study notes: read this together with the matching proc wrapper. The most instructive pairs are `nfs42_proc_copy`/`nfs4_xdr_enc_copy`/`nfs4_xdr_dec_copy` and the xattr paths.
