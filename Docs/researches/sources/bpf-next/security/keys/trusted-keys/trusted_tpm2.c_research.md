# Research: sources/bpf-next/security/keys/trusted-keys/trusted_tpm2.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_tpm2.c`
- Purpose: TPM 2.0 support for trusted keys, including ASN.1 blob encoding/decoding and TPM2 `Create`, `Load`, and `Unseal` command helpers.
- Important symbols/config: `tpm2_key_encode()`, `tpm2_key_decode()`, ASN.1 decoder callbacks `tpm2_key_parent/type/pub/priv`, `tpm2_buf_append_auth()`, `tpm2_seal_trusted()`, `tpm2_load_cmd()`, `tpm2_unseal_cmd()`, `tpm2_unseal_trusted()`.
- Dependencies: ASN.1 encoder/decoder support, OID registry, TPM2 session/HMAC helpers, generated `tpm2key.asn1.h`, and common trusted-key options/payload.
- Integration role: backend submodule used from `trusted_tpm1.c` when the active TPM is TPM2, providing a more structured blob format than the old raw format.
- Risks: supports both “new” ASN.1 blob format and fallback “old format”, which complicates unseal and migratable detection; policy-session support is incomplete and explicitly warns that only password-style policies are realistically usable from this code path.
- Study notes: the ASN.1 encode/decode layer is the tooling/ABI-critical part; it defines how TPM2 sealed blobs are persisted across kernel/userspace boundaries.
