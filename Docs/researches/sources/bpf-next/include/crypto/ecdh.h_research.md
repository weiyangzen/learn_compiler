# Research: sources/bpf-next/include/crypto/ecdh.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/ecdh.h`
Purpose: helper struct and encode/decode routines for ECDH private keys passed via the KPP API. Key symbols/config: NIST curve IDs, `struct ecdh`, and `crypto_ecdh_{key_len,encode_key,decode_key}`. Dependencies/integration: analogous to `dh.h`, but for packed ECDH secrets used with `crypto_kpp_set_secret()`. Risks/study notes: only private key bytes are modeled here, not public points or curve choice in the struct, so curve selection must come from the surrounding algorithm context.
