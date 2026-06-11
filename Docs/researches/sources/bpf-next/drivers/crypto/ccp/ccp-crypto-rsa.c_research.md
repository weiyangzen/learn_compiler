# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-rsa.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-rsa.c`
Purpose: async RSA akcipher frontend. Important symbols: key parsing/storage helpers, `ccp_rsa_setpubkey/setprivkey`, `ccp_rsa_crypt()`, `ccp_rsa_maxsize()`, registration table `rsa_algs[]`. Dependencies: kernel RSA parser helpers, akcipher API, CCP RSA engine. Integration role: parses ASN.1-style public/private keys, strips leading zeros, stores exponent/modulus/private exponent in SG-backed buffers, then submits RSA encrypt/decrypt operations. Risks/study notes: only raw RSA operation wiring is visible, not padding schemes; max supported key length checked as 8..4096 bits in frontend even though v5 hardware can do larger widths elsewhere, so visible crypto API path is narrower.
