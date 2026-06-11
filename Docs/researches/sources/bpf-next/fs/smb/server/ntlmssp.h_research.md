# Research: sources/bpf-next/fs/smb/server/ntlmssp.h

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/ntlmssp.h`
- Purpose: protocol constants and packed wire structs for NTLMSSP negotiation/authentication, plus per-session NTLM auth working state.
- Important symbols: negotiate flags such as `NTLMSSP_NEGOTIATE_SIGN`, `NTLMSSP_NEGOTIATE_TARGET_INFO`, `NTLMSSP_NEGOTIATE_128`; packed wire structs `security_buffer`, `negotiate_message`, `challenge_message`, `authenticate_message`, `target_info`, `ntlmv2_resp`; and `struct ntlmssp_auth`.
- Dependencies: endian types and SMB key sizes; `CIFS_KEY_SIZE`, `CIFS_CRYPTO_KEY_SIZE`, and related constants are reused by session/auth code.
- Integration role: defines the binary layout that session setup/authentication code must parse and emit exactly; `struct ksmbd_session` includes `sess_key` sized from this header.
- Risks: these structures are ABI-critical and packed; any layout drift breaks interop. Flag handling is subtle because some capability combinations control signing/sealing/session key derivation.
- Study notes: read alongside session setup/auth implementation. The header alone shows which NTLMSSP features the server expects to negotiate.
