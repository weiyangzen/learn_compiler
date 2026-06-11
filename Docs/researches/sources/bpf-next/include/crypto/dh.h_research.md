# Research: sources/bpf-next/include/crypto/dh.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/dh.h`
Purpose: helper struct and encode/decode routines for passing Diffie-Hellman secrets through the KPP API. Key symbols/config: `struct dh` with private key and domain parameters, plus `crypto_dh_{key_len,encode_key,decode_key}` and unchecked `__crypto_dh_decode_key()`. Dependencies/integration: bridges structured DH parameters to the packed secret blob expected by `crypto_kpp_set_secret()`. Risks/study notes: decode points into the original buffer rather than copying, so lifetime/immutability of `buf` matters.
