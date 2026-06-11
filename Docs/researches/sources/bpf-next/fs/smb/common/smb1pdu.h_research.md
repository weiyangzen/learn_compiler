# Research: sources/bpf-next/fs/smb/common/smb1pdu.h

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/common/smb1pdu.h`
- Purpose: declares SMB1/CIFS wire headers and the SMB1 negotiate request format.
- Important symbols/configuration: `SMB1_PROTO_NUMBER`, packed `struct smb_hdr`, and `SMB_NEGOTIATE_REQ`.
- Dependencies: kernel integer/endian types; no local includes are shown here, so it expects includers to bring in the needed definitions/macros.
- Integration role: provides legacy SMB1 PDU layout definitions for request construction and response parsing.
- Risks: field endianness is mixed and matches the on-wire format, so callers must respect the specific `__le16`/`__le32` annotations instead of assuming native order. Being packed ABI structs, any layout drift is protocol-breaking.
- Study notes: `smb_hdr` includes both DOS-style split error fields and unified `CifsError` via a union, reflecting SMB1’s older status encoding.
