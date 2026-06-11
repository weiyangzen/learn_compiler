# Research: sources/bpf-next/include/linux/sunrpc/gss_krb5.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/gss_krb5.h`
Purpose: Kerberos-specific constants for the RPCSEC_GSS Kerberos mechanism. Important symbols/config: token IDs (`KG_TOK_*`, `KG2_TOK_*`), checksum and enctype IDs, size limits (`GSS_KRB5_MAX_KEYLEN`, `GSS_KRB5_MAX_CKSUM_LEN`), and key-usage constants for sign/seal/integrity derivation. Dependencies/integration: bridges `auth_gss.h`/`gss_err.h` with kernel crypto (`crypto/skcipher.h`). Risks/study notes: the numeric constants are wire/protocol values; legacy and modern enctypes coexist; negative checksum types and RFC/IANA mappings need exact handling.
