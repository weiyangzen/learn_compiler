# Research: sources/bpf-next/crypto/dh_helper.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/dh_helper.c`
- Purpose: helper ABI for encoding/decoding DH secrets into the generic `struct kpp_secret` blob format used by KPP drivers.
- Important symbols/configuration: `crypto_dh_key_len()` computes serialized size; `crypto_dh_encode_key()` writes `kpp_secret`, then `key_size/p_size/g_size`, then raw buffers; `__crypto_dh_decode_key()` exposes in-buffer pointers without allocation; `crypto_dh_decode_key()` adds sanity checks on relative sizes and nonzero `p`.
- Dependencies/integration: shared by DH implementations and callers preparing KPP secret blobs; depends only on `crypto/dh.h` and `crypto/kpp.h`.
- Risks/study notes: decode is zero-copy and trusts the backing buffer lifetime; helper intentionally rejects `key` or `g` longer than `p` because some drivers assume that invariant; this file defines the wire format expected by `dh_set_secret()`.
