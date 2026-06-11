# Research: sources/bpf-next/crypto/ecdh_helper.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecdh_helper.c`
- Purpose: helper serializer/deserializer for ECDH KPP secret blobs.
- Important symbols/configuration: `crypto_ecdh_key_len()` is `sizeof(kpp_secret)+sizeof(short)+key bytes`; `crypto_ecdh_encode_key()` writes secret header plus `key_size`; `crypto_ecdh_decode_key()` validates type/length and returns an in-buffer key pointer.
- Dependencies/integration: shared by ECDH callers and `ecdh_set_secret()`; depends only on generic KPP secret ABI.
- Risks/study notes: unlike DH, ECDH helper only serializes the private key bytes, not curve metadata; curve selection therefore comes from the algorithm instance name, not the secret blob.
