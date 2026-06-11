# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs.c`
Implements symmetric crypto algorithm registration and request construction for QAT-backed Linux crypto API operations: AEAD `authenc(hmac(sha1|sha256|sha512),cbc(aes))` plus skcipher `cbc(aes)`, `ctr(aes)`, and `xts(aes)`. It builds content descriptors and firmware requests, manages per-tfm DMA state, updates IVs, and routes completions via `qat_alg_callback`.

Important symbols are `qat_alg_aead_init_enc_session`, `qat_alg_aead_init_dec_session`, `qat_alg_skcipher_init_com`, `qat_alg_xts_reverse_key`, and the callback/update-IV path. Risks/study notes: per-key DMA allocations are long-lived tfm state, AES-XTS 192-bit halves fall back to software, AES-V2 capability changes UCS-slice handling, and several offset calculations rely on exact packed descriptor layout.
