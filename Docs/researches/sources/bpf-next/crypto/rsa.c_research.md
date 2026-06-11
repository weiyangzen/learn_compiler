# Research: sources/bpf-next/crypto/rsa.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/rsa.c`
Purpose: generic RSA akcipher implementation plus registration of PKCS#1-related templates. Important symbols: `rsa_mpi_key` stores CRT components, `_rsa_enc()` and `_rsa_dec_crt()` do modular exponentiation, `rsa_set_{pub,priv}_key()` parse BER keys into MPIs, and `rsa_check_key_length()` / `rsa_check_exponent_fips()` enforce FIPS policy. Dependencies: MPI library, RSA ASN.1 helpers, FIPS mode, akcipher/template APIs, and external template objects `rsa_pkcs1pad_tmpl`/`rsassa_pkcs1_tmpl`. Integration role: base raw RSA primitive on which higher-level padding/signature templates depend. Risks/study notes: decryption uses CRT only; if private key parsing omits CRT fields, this implementation has no non-CRT fallback.
