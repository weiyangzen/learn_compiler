# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-xts.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes-xts.c`
Purpose: skcipher `xts(aes)` support with hardware fast path plus software fallback. Important symbols: unit-size map `xts_unit_sizes[]`, `ccp_aes_xts_setkey()`, `ccp_aes_xts_crypt()`, fallback `tfm_skcipher`. Dependencies: XTS key verifier, `ccp_version()`, fallback skcipher allocation, CCP XTS engine. Integration role: only offloads exact supported sector/unit sizes and allowed key sizes; otherwise forwards to fallback `xts(aes)` implementation while preserving async API behavior. Risks/study notes: hardware path is much narrower than generic XTS semantics; v3 only supports AES-128 XTS; request ctx embeds fallback request “at the end”, so layout assumptions in `ccp_crypto.h` matter.
