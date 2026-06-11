# Research: sources/bpf-next/net/mptcp/crypto.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/crypto.c`
- Purpose: SHA-256 based key derivation and HMAC primitives used by MPTCP handshakes and authentication.
- Important symbols/config: `mptcp_crypto_key_sha()` hashes a 64-bit key and derives the token from digest word 0 and the IDSN from digest words 6-7; `mptcp_crypto_hmac_sha()` computes SHA-256 HMAC over two 64-bit keys plus caller-provided message bytes.
- Dependencies: `crypto/sha2.h`, `sha256()`, and `hmac_sha256_usingrawkey()`.
- Integration role: foundational crypto helper for MP_CAPABLE/MP_JOIN option logic and token generation.
- Risks/study notes: endianness is explicit with big-endian input packing; IDSN extraction uses a cast into the digest buffer, so layout assumptions matter; only HMAC symbol is conditionally exported for KUnit modules.
