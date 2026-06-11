# Research: sources/bpf-next/fs/smb/common/smbacl.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/common/smbacl.h`
- Purpose: wire-format definitions for Windows security descriptors, ACLs, ACEs, and SIDs used by SMB ACL/xattr handling.
- Important symbols: ACE type/flag macros, SID sizing constants, `DOMAIN_USER_RID_LE`, enums for generic ACE result and SID semantic types, plus packed structs `smb_ntsd`, `smb_sid`, `smb_acl`, `smb_ace`.
- Dependencies: kernel integer/endian types (`__u8`, `__le16`, `__le32`) and packed layout; no functions here.
- Integration role: shared on-the-wire schema between ACL parsing/serialization code and SMB security descriptor operations.
- Risks: `struct smb_sid` embeds the max subauthority array, so callers must honor `num_subauth` rather than assuming the whole array is valid. Packed structs make alignment-sensitive direct access risky on some architectures if copied improperly.
- Study notes: `SID_STRING_BASE_SIZE` and `SID_STRING_SUBAUTH_SIZE` document exact sizing assumptions for textual SID conversion; `CIFS_SID_BASE_SIZE` is the fixed part before variable subauthorities.
