# Research: sources/bpf-next/fs/smb/server/ndr.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/ndr.c`
- Purpose: implements NDR-like serialization/deserialization for extended attribute payloads: DOS attributes, POSIX ACL metadata, and NT ACL blobs.
- Important symbols: `struct ndr` is a simple growable blob writer/reader; helper writers/readers (`ndr_write_int*`, `ndr_read_int*`, `ndr_write_string`, etc.) enforce little-endian encoding and alignment. Exported entry points are `ndr_encode_dos_attr`, `ndr_decode_dos_attr`, `ndr_encode_posix_acl`, `ndr_encode_v4_ntacl`, and `ndr_decode_v4_ntacl`.
- Dependencies: xattr-specific structs (`xattr_dos_attrib`, `xattr_smb_acl`, `xattr_ntacl`), inode/idmap helpers, and kernel allocators. Layout conventions depend on SMB/NDR-compatible consumers elsewhere.
- Integration role: this file is an ABI boundary between in-kernel metadata and on-disk or xattr-stored binary descriptors used by ksmbd to persist DOS/ACL state.
- Risks: manual offset/alignment management is fragile; most encoders allocate fixed initial buffers and grow in 1 KiB chunks. Decode paths validate versions and bounds, but some data is intentionally skipped, so compatibility depends on stable external layout. Memory ownership of `n->data` and decoded `acl->sd_buf` is left to callers.
- Study notes: trace the exact xattr formats expected by ksmbd VFS code; `version` handling shows coexistence of multiple persisted metadata layouts.
