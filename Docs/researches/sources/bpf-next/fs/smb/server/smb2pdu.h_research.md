# Research: sources/bpf-next/fs/smb/server/smb2pdu.h

Source group: `group-003670-84888240ff43`
Grouped report: `Docs/researches/groups/group-003670-84888240ff43_research.md`

## `sources/bpf-next/fs/smb/server/smb2pdu.h`
Purpose: local SMB2/SMB3 PDU support header for the server implementation. It defines constants, wire-adjacent helper structs, capability sizes, POSIX/durable/create-context payload layouts, and prototypes for the command handlers and signing/encryption helpers implemented in `smb2pdu.c` and related files.

Important symbols/configuration:
- Protocol sizing/tuning: `SMB2_MAX_CREDITS`, `SMB21_DEFAULT_IOSIZE`, `SMB3_DEFAULT_TRANS_SIZE`, `SMB3_MIN_IOSIZE`, `SMB3_MAX_IOSIZE`, `SMB3_MAX_MSGSIZE`.
- Negotiate-context placement: `OFFSET_OF_NEG_CONTEXT`, conditional on `CONFIG_SMB_SERVER_KERBEROS5`.
- Session state bits/timeouts: `SMB2_SESSION_EXPIRED`, `SMB2_SESSION_IN_PROGRESS`, `SMB2_SESSION_VALID`, `SMB2_SESSION_TIMEOUT`.
- Durable handle policy: `DURABLE_HANDLE_MAX_TIMEOUT`.
- IOCTL/FSCTL helpers: `SMB2_0_IOCTL_IS_FSCTL`, `sockaddr_storage_rsp`, `file_object_buf_type1_ioctl_rsp`, `file_sparse`.
- Query/set info payload structs: `smb2_file_access_info`, `smb2_file_standard_info`, `smb2_file_stream_info`, `smb2_file_alloc_info`, `smb2_file_mode_info`, `smb2_file_comp_info`, `smb2_file_attr_tag_info`, EA request/response structs.
- Create context payload structs: `create_alloc_size_req`, `create_durable_rsp`, `create_ea_buf_req`, `create_sd_buf_req`, `create_posix_rsp`.
- POSIX support constants: `POSIX_TYPE_*`, `POSIX_FILETYPE_SHIFT`, plus `smb2_posix_info`.

Dependencies:
- Pulls in `ntlmssp.h` and `smbacl.h`, so it sits near auth and ACL definitions rather than being a pure wire-format header.
- Uses many SMB protocol types that must come from other server/common headers (`create_context_hdr`, socket address structs, SID/NTSD types, SMB2 constants).

Integration role:
- Provides the ABI-like local contract between the PDU implementation and the rest of the server: shared struct layouts must match on-the-wire expectations, and exported prototypes define the SMB2 command surface.
- Encodes configuration-sensitive layout assumptions, especially `OFFSET_OF_NEG_CONTEXT`, which must stay in sync with negotiate-response composition.

Risks:
- Layout correctness is critical: nearly every struct is `__packed`, so accidental field changes or mismatched included definitions would corrupt wire compatibility.
- Size macros for file/system info classes appear to document response lengths, but they are easy to misuse because many corresponding responses are variable-length.
- `OFFSET_OF_NEG_CONTEXT` depends on Kerberos build configuration; if response composition changes without updating the constant, SMB3.1.1 negotiate contexts would shift incorrectly.

Study notes:
- Use this header as a map of the file-local wire payloads that `smb2pdu.c` fills or parses.
- The function prototype list is a good index for the implementation’s major entry points.
- The packed structs here are the most relevant artifacts for ABI/tooling review because they define exact response/request sublayouts used during info/query/create/ioctl flows.
