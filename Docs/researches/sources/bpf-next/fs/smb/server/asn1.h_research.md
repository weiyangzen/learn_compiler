# Research: sources/bpf-next/fs/smb/server/asn1.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/asn1.h`
- Purpose: small public header for SPNEGO decode/build entrypoints.
- Important symbols: prototypes for `ksmbd_decode_negTokenInit`, `ksmbd_decode_negTokenTarg`, `build_spnego_ntlmssp_neg_blob`, `build_spnego_ntlmssp_auth_blob`.
- Dependencies: depends on `struct ksmbd_conn`, `u16`, and callers including the right type definitions beforehand.
- Integration role: separates the ASN.1 implementation from SMB session/auth code that consumes or emits security blobs.
- Risks: no forward declaration of `struct ksmbd_conn` here, so include ordering matters.
- Study notes: interface is intentionally narrow; all lower-level ASN.1 callbacks stay private to `asn1.c`.
