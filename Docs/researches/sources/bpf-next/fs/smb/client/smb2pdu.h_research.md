# Research: sources/bpf-next/fs/smb/client/smb2pdu.h

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smb2pdu.h`
- Purpose: SMB2/SMB3 PDU/type definitions and constants used by request builders/parsers, especially for CREATE contexts, directory info, ioctl payloads, and RDMA transform metadata.
- Important symbols/configuration:
  - Size constants: `SMB2_TRANSFORM_HEADER_SIZE`, `MAX_SMB2_HDR_SIZE`, `SMB2_READWRITE_PDU_HEADER_SIZE`, `MAX_SMB2_CREATE_RESPONSE_SIZE`, `SMB2_CREATE_IOV_SIZE`, `SMB2_IOCTL_IOV_SIZE`, `SMB2_QUERY_DIRECTORY_IOV_SIZE`.
  - RDMA transform structs: `smb2_rdma_transform`, `smb2_rdma_crypto_transform`.
  - Error/redirect payloads: `smb2_symlink_err_rsp`, `smb2_error_context_rsp`, `share_redirect_error_context_rsp`.
  - CREATE context structs used directly by `smb2pdu.c`: `crt_twarp_ctxt`, `crt_query_id_ctxt`, `crt_sd_ctxt`, `smb2_create_ea_ctx`, plus POSIX response types `create_posix_rsp`, `smb2_posix_info`, `smb2_posix_info_parsed`.
  - WSL xattr names and min/max EA response sizes.
- Dependencies: includes `cifsacl.h` and depends on many CIFS/SMB structs declared elsewhere (`create_context_hdr`, `smb2_hdr`, `smb3_sd`, `smb_sid`).
- Integration role: schema/header companion for `smb2pdu.c` and other protocol code; most of the request/response assembly logic in the `.c` file writes these packed layouts directly.
- Risks:
  - Almost everything is `__packed` and wire-format sensitive; field order and size changes would be ABI/protocol breaks.
  - Several structs contain variable-length tails, so callers must pair them with strict bounds checking.
- Study notes: use this file together with `smb2pdu.c`; the `.h` explains the exact binary layout while the `.c` shows how offsets, lengths, and alignment are populated.
