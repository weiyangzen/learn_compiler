# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-aes.c`
Purpose: common skcipher AES support for ECB/CBC/CTR and RFC3686 CTR. Important symbols: `ccp_aes_setkey()`, `ccp_aes_crypt()`, RFC3686 nonce/IV handling, `aes_algs[]`, `ccp_register_aes_algs()`. Dependencies: skcipher API, RFC3686 constants, CCP command enqueue path. Integration role: registers per-mode algorithms gated by `ccp_version()`, builds AES commands, and updates IV on completion for stateful modes. Risks/study notes: block-size validation is enforced only for ECB/CBC; CTR modes depend on caller IV management; RFC3686 temporarily rewrites `req->iv` and restores it in completion callback.
