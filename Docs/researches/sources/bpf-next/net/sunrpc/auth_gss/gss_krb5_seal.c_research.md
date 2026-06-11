# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_seal.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_seal.c`
- Purpose: Kerberos v2 MIC-token generation for outbound integrity protection.
- Important symbols/config:
  - `setup_token_v2()`: fills RFC 4121 MIC token header, including sender/subkey flags.
  - `gss_krb5_get_mic_v2()`: appends 64-bit sequence number, computes checksum, and reports context expiry.
- Dependencies: `gss_krb5_checksum()`, `atomic64` sequence counter, token constants from `gss_krb5.h`.
- Integration role: referenced through each enctype’s `get_mic` function pointer and ultimately used by generic verifier/wrap paths.
- Risks: token layout is fixed-format; any mismatch in flags or checksum length breaks peer verification.
- Study notes: MIC sequencing is 64-bit and no longer uses the older direction-indicator encoding.
