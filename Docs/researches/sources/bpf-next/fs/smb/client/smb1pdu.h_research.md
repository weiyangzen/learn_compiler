# Research: sources/bpf-next/fs/smb/client/smb1pdu.h

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1pdu.h`
- Purpose: primary SMB1/CIFS wire-format and constant definition header, including commands, flags, capabilities, packed request/response structs, info levels, and Unix-extension payloads.
- Important symbols: command codes (`SMB_COM_*`), flag bits (`SMBFLG*`, `SMBFLG2*`), attribute/create/share constants, capability bits (`CAP_*`), packed PDU structs like `SESSION_SETUP_ANDX`, `OPEN_REQ/RSP`, `READ_RSP`, `LOCK_REQ`, transact2 request/response layouts, Unix extension structs like `FILE_UNIX_BASIC_INFO`, `cifs_posix_acl`.
- Dependencies: includes common SMB1 PDU header and basic kernel types; much of the rest of SMB1 code depends on these layouts exactly.
- Integration role: ABI-defining header for SMB1 on-wire compatibility and many SMB1-only feature extensions.
- Risks: packed wire structs, mixed endian fields, obsolete/quirky protocol behavior, and duplicated capability names make misuse easy; many comments call out spec bugs or legacy-server differences.
- Study notes: use it as a reference, not a narrative. Group concepts mentally by area: core header/flags, session/tree/open/read/write, transact2, Unix extensions, and info-level payloads.
