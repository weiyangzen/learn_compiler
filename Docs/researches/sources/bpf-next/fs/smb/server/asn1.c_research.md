# Research: sources/bpf-next/fs/smb/server/asn1.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/asn1.c`
- Purpose: SPNEGO/ASN.1 BER decode and encode helpers for SMB session setup authentication blobs.
- Important symbols: `ksmbd_decode_negTokenInit()`, `ksmbd_decode_negTokenTarg()`, `build_spnego_ntlmssp_neg_blob()`, `build_spnego_ntlmssp_auth_blob()`, OID callbacks `ksmbd_gssapi_this_mech()`, `ksmbd_neg_token_init_mech_type()`, token capture helpers.
- Dependencies: kernel OID registry (`look_up_OID`, `sprint_oid`), generated ASN.1 decoders, `struct ksmbd_conn`, auth mechanism constants from `auth.h`, allocation via `KSMBD_DEFAULT_GFP`.
- Integration role: decodes client SPNEGO mech lists/tokens into `ksmbd_conn` fields and builds server SPNEGO replies wrapping NTLMSSP blobs.
- Risks: `encode_asn_tag()` manually computes BER lengths and nested tags; any length bug would produce malformed auth blobs. `ksmbd_neg_token_alloc()` overwrites `conn->mechToken` without local cleanup, so lifecycle correctness depends on higher-level connection teardown.
- Study notes: supported auth OIDs are NTLMSSP, Microsoft Kerberos, Kerberos, and Kerberos U2U; the first advertised mech becomes `preferred_auth_mech`. The hardcoded NTLMSSP OID string is used only for reply construction.
