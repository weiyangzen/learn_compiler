# Research: sources/bpf-next/crypto/rsa_helper.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/rsa_helper.c`
Purpose: ASN.1 decode callbacks and exported BER parsers for RSA keys. Important symbols: `rsa_get_{n,e,d,p,q,dp,dq,qinv}` validate field presence/size and populate `struct rsa_key`, while `rsa_parse_{pub,priv}_key()` invoke generated ASN.1 decoders. Dependencies: `rsapubkey.asn1.h`, `rsaprivkey.asn1.h`, `asn1_ber_decoder()`, and FIPS checks in `rsa_get_n()`. Integration role: low-level parsing utility consumed by `rsa.c` and other RSA wrappers. Risks/study notes: most callbacks only enforce relative size bounds, not semantic number validity; later layers must do stronger checks.
