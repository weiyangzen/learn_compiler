# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_unseal.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_unseal.c`
- Purpose: Kerberos v2 MIC-token verification for inbound integrity checks.
- Important symbols/config:
  - `gss_krb5_verify_mic_v2()`: validates token type, sender flag, reserved bytes, recomputed checksum, and context expiry.
- Dependencies: opposite-direction sign key selection (`initiator_sign` vs `acceptor_sign`), `gss_krb5_checksum()`, token constants.
- Integration role: counterpart to `gss_krb5_get_mic_v2()`, plugged into enctype `verify_mic`.
- Risks:
  - Sequence number bytes are intentionally not checked here because RPCSEC_GSS handles sequencing elsewhere.
  - Uses `memcmp` for checksum compare; correctness matters more than side-channel resistance in this path, but it is still notable.
- Study notes: compare this with `gss_validate()` in `auth_gss.c`; the latter validates RPC reply verifiers, while this validates mechanism MIC tokens.
