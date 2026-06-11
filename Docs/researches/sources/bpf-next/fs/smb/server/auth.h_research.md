# Research: sources/bpf-next/fs/smb/server/auth.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/auth.h`
- Purpose: public auth/crypto interface and small auth constants.
- Important symbols: `AUTH_GSS_LENGTH`/`AUTH_GSS_PADDING` vary with `CONFIG_SMB_SERVER_KERBEROS5`; auth mech flags; prototypes for NTLMSSP parsing, Kerberos auth, signing, key derivation, preauth hashing, and message crypto.
- Dependencies: includes `ntlmssp.h`; forward-declares core ksmbd structs.
- Integration role: shared contract between session setup logic and auth implementation.
- Risks: compile-time Kerberos toggle changes packet layout constants, so callers must size buffers from these macros rather than hardcode values.
- Study notes: the header exposes both protocol parsing and post-auth cryptographic setup, reflecting how tightly SMB auth and transport security are coupled.
