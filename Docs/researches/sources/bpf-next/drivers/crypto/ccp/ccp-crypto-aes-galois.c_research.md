# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-galois.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-galois.c`
Purpose: AEAD `gcm(aes)` support for CCP v5+. Important symbols: `ccp_aes_gcm_setkey()`, `ccp_aes_gcm_setauthsize()`, `ccp_aes_gcm_crypt()`, `aes_aead_algs[]`. Dependencies: AEAD API, GCM/CTR constants, `ccp_version()` gating, CCP AES command path. Integration role: prepares 16-byte counter block from 12-byte IV, submits combined AAD+payload request to CCP AES-GCM engine, and registers algorithm only on supported hardware versions. Risks/study notes: completion callback is a no-op; no visible fallback path despite `CRYPTO_ALG_NEED_FALLBACK`; algorithm definition advertises `.mode = CCP_AES_MODE_GHASH` while setkey sets `CCP_AES_MODE_GCM`, worth checking against hardware API expectations.
