# Research: sources/bpf-next/fs/smb/server/ndr.h

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/ndr.h`
- Purpose: declares the minimal NDR buffer type and exported encode/decode entry points for DOS attr, POSIX ACL, and NT ACL handling.
- Important symbols: `struct ndr { data, offset, length }` and `NDR_NTSD_OFFSETOF`, which likely anchors security descriptor offsets in related code. It also declares `ndr_encode_v3_ntacl()` without an implementation in the visible subset.
- Dependencies: relies on external xattr/inode/idmap types supplied by other SMB/VFS headers.
- Integration role: shared ABI-facing contract for code that needs to serialize or deserialize security metadata.
- Risks: the header exposes raw buffer management rather than an opaque API, so callers can misuse `offset/length`. The undeclared visible implementation for `ndr_encode_v3_ntacl()` suggests important behavior exists elsewhere.
- Study notes: treat this as the serialization API surface; check all call sites to see which metadata versions are still actively used.
