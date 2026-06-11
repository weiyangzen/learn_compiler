# Research: sources/bpf-next/include/crypto/authenc.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/authenc.h`
Purpose: helpers for parsing combined authentication+encryption keys for the `authenc`/Kerberos-style wrappers. Key symbols/config: attribute IDs, `crypto_authenc_key_param`, `crypto_authenc_keys`, and extraction helpers `crypto_authenc_extractkeys()` / `crypto_krb5enc_extractkeys()`. Dependencies/integration: used by composite AEAD-style wrappers that pack auth and enc subkeys into one encoded blob. Risks/study notes: the API is parse-only; all format/length validation burden sits in the extraction routines.
