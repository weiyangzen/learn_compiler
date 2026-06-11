# Research: sources/bpf-next/fs/smb/server/smb2misc.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/smb2misc.c`
- Purpose: validates SMB2 request framing, structure sizes, variable-length buffer placement, and credit-charge rules; also exposes SMB2 negotiate request dispatch.
- Important symbols: `smb2_req_struct_sizes`, `has_smb2_data_area`, `smb2_get_data_area_len()`, `smb2_calc_size()`, `smb2_validate_credit_charge()`, and exported `ksmbd_smb2_check_message()`.
- Dependencies: SMB2 protocol struct layouts from `smb_common.h`, status codes, session/connection state, and RFC1002 framing helpers.
- Integration role: this is a defensive parser at the protocol boundary. `server.c` calls `ksmbd_verify_smb_message()`, and this file provides SMB2-specific structural validation before command dispatch.
- Risks: parser correctness directly affects security. The code carefully bounds offsets, lengths, compound `NextCommand`, lock array sizing, and credits; any gap could enable malformed request handling or resource abuse. Some compatibility exceptions are intentionally lenient for real-world clients.
- Study notes: this file is key to understanding what ksmbd considers a valid SMB2 PDU and where it tolerates non-ideal client behavior.
