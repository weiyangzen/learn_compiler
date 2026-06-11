# Research: sources/bpf-next/fs/smb/client/cifsacl.h

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsacl.h`
- Purpose: local ACL definitions supplementing common SMB ACL structs with CIFS-specific masks, length constants, and SMB3 security descriptor wire-layout helpers.
- Important symbols: `ACL_OWNER_MASK`, `ACL_GROUP_MASK`, `ACL_EVERYONE_MASK`, `DEFAULT_SEC_DESC_LEN`, `struct smb3_sd`, `struct smb3_acl`, `struct owner_sid`, `MIN_SID_LEN`, `MIN_SEC_DESC_LEN`.
- Dependencies/config: includes `../common/smbacl.h`; the CamelCase SMB3 structs are explicitly aligned to MS-DTYP/MS-SMB2 field naming and wire format.
- Integration role: shared type/constant layer for ACL build/parse code in `cifsacl.c`, especially for minimum/estimated buffer sizing and special owner/group SID encoding.
- Risks/study notes: `DEFAULT_SEC_DESC_LEN` assumes a compact descriptor shape and is only a floor, not a proof of sufficiency for arbitrary ACL rewrites; `owner_sid` encodes only the 3-subauthority NFS-style special SID case.
