# Research: sources/bpf-next/fs/smb/client/rfc1002pdu.h

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/rfc1002pdu.h`
- Purpose: defines RFC1002 session packet constants and the packed wire struct used before SMB payload exchange.
- Important symbols: packet type constants like `RFC1002_SESSION_MESSAGE`, `RFC1002_SESSION_REQUEST`, `RFC1002_SESSION_KEEP_ALIVE`; `RFC1002_LENGTH_EXTEND`; `struct rfc1002_session_packet`; negative-session error codes.
- Dependencies: only basic kernel integer types; comments note these fields are big-endian unlike SMB/CIFS payloads.
- Integration role: low-level transport framing for NetBIOS-over-TCP session setup/keepalive/retarget handling.
- Risks: endian mismatch versus normal SMB structs is easy to misuse; the unioned trailer layout depends on packet type.
- Study notes: this file is protocol framing, not CIFS semantics.
