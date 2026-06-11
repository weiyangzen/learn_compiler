# Research: sources/bpf-next/fs/smb/client/smb2proto.h

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smb2proto.h`
- Purpose: public internal interface for SMB2/SMB3 client protocol code. It exposes operation entry points, helpers, and parsing/validation functions to the rest of the CIFS client.
- Important symbols/configuration:
  - Core transport/protocol helpers: `smb2_check_message`, `smb2_calc_size`, `smb2_get_data_area_len`, `smb2_verify_signature`, `smb2_check_receive`, `smb2_setup_request`, `smb2_setup_async_request`.
  - High-level SMB2 worker APIs: `SMB2_negotiate`, `SMB2_sess_setup`, `SMB2_tcon`, `SMB2_open`, `SMB2_ioctl`, `SMB2_read`, `SMB2_write`, `SMB2_query_directory`, `SMB2_set_*`, `SMB2_lock`, `SMB2_lease_break`, etc.
  - Reconnect/replay and multichannel helpers: `smb2_reconnect_server`, `smb2_set_replay`, `smb2_should_replay`.
  - POSIX-specific parse/query helpers: `smb311_posix_mkdir`, `SMB311_posix_qfs_info`, `posix_info_parse`, `posix_info_sid_size`.
  - KUnit-only error-map test exposure under `CONFIG_SMB_KUNIT_TESTS`.
- Dependencies: pulls in `linux/nls.h`, `linux/key-type.h`, and `cached_dir.h`; all major CIFS structures are referenced by pointer.
- Integration role: boundary between SMB2 implementation files and the wider client; this header shows what functionality other modules are expected to call.
- Risks:
  - Very broad surface area; changes here ripple across many files.
  - Several APIs expose raw wire buffers or caller-managed memory, so ownership conventions matter.
- Study notes: this file is the quickest map of the SMB2 subsystem. Follow prototypes into `smb2pdu.c` for request logic and `smb2transport.c` for signing/mid handling.
