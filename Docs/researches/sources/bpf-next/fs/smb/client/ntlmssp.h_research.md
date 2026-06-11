# Research: sources/bpf-next/fs/smb/client/ntlmssp.h

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/ntlmssp.h`
- Purpose: NTLMSSP protocol constants, flags, AV-pair IDs, and packed wire-structure layouts for negotiate/challenge/authenticate messages.
- Important symbols/config: negotiate flags like `NTLMSSP_NEGOTIATE_SIGN`, `NTLMSSP_NEGOTIATE_SEAL`, `NTLMSSP_NEGOTIATE_EXTENDED_SEC`, structure types `SECURITY_BUFFER`, `NEGOTIATE_MESSAGE`, `CHALLENGE_MESSAGE`, `AUTHENTICATE_MESSAGE`, `struct ntlmssp_version`, and builder/decoder prototypes at the end.
- Dependencies: little-endian integer types, `CIFS_CRYPTO_KEY_SIZE`, and session/server types referenced by the prototypes.
- Integration role: defines the ABI/wire contract for NTLMSSP authentication paths implemented elsewhere.
- Risks/study notes: all message structs are `__packed`, so field layout is part of the wire ABI. The file contains both older typedef-style names and newer struct names for negotiate messages; keep track of which builders use which layout.
