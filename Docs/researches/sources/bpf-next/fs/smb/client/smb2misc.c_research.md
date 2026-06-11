# Research: sources/bpf-next/fs/smb/client/smb2misc.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2misc.c`
Mixed SMB2/3 protocol utility layer: frame validation/length calculation, UTF-16 path conversion, lease/oplock break handling, cancelled-command cleanup, and SMB3.1.1 preauth hash updates.

Important symbols and flow:
- Validation/size:
  - `check_smb2_hdr()`, `smb2_check_message()`: validate protocol ID, MID, response direction, structure sizes, command bounds, negotiated-context framing, and tolerated padding/quirks.
  - `smb2_rsp_struct_sizes[]`, `has_smb2_data_area[]`: per-command structural metadata tables.
  - `smb2_get_data_area_len()` and `smb2_calc_size()`: compute variable-area offset/length and overall PDU size.
  - `get_neg_ctxt_len()`: SMB3.11 negotiate-context length accounting.
- Path and lease helpers:
  - `cifs_convert_path_to_utf16()`: strips leading `\` or POSIX `/` before UTF-16 conversion.
  - `smb2_get_lease_state()`: derive requested lease bits from inode oplock/cache flags and mount cache policy.
- Break handling:
  - `smb2_is_valid_oplock_break()`, `smb2_is_valid_lease_break()`, `smb2_tcon_has_lease()`, `smb2_tcon_find_pending_open_lease()`, `smb2_queue_pending_open_break()`: locate matching open files or pending opens, update lease/oplock state, and queue break processing/acks.
- Cancelled command cleanup:
  - `smb2_cancelled_close_fid()`, `__smb2_handle_cancelled_cmd()`, `smb2_handle_cancelled_close()`, `smb2_handle_cancelled_mid()`: asynchronously close server handles leaked by interrupted CREATE/CLOSE flows.
- Security:
  - `smb311_update_preauth_hash()`: updates the SMB3.1.1 preauth SHA-512 transcript hash for NEGOTIATE and relevant SESSION_SETUP packets.

Dependencies:
- Core CIFS session/tcon/open-file lists, SMB2 protocol structs, cached-dir lease support, workqueues, tracing, SHA-512 crypto, and NT status constants.

Integration role:
- This is shared SMB2 infrastructure used by transport, open/create, reconnect, oplock/lease state management, and SMB3 auth negotiation.

Risks:
- Frame-length validation intentionally allows several server quirks; relaxing checks too far can become a parsing/security issue.
- Lease/oplock break handling traverses shared session/tcon/open-file lists under locks and queues async work; lifetime and lock-order bugs would be high impact.
- Cancelled-command cleanup protects against server-handle leaks, so failures here can cause persistent remote resource leaks after interrupted I/O.

Study notes:
- This file is the SMB2 analogue to SMB1 transport validation in `smb1transport.c`, but broader: it also owns lease-break and preauth-hash behavior.
- The tolerated exceptions in `smb2_check_message()` are worth reading carefully; they encode real interoperability knowledge with Windows and macOS servers.
