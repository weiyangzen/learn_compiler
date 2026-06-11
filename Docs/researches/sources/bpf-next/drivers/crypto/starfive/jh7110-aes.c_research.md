# Research: sources/bpf-next/drivers/crypto/starfive/jh7110-aes.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/starfive/jh7110-aes.c`
- Purpose: StarFive JH7110 AES driver implementing ECB/CBC/CTR skcipher and GCM/CCM AEAD on top of a shared crypto device and DMA engine.
- Important symbols: `starfive_aes_hw_init()` resets/programs the AES core, writes key/IV/nonce/lengths, and starts CCM/GCM flows; `starfive_aes_map_sg()` walks SGs and submits one-segment DMA transfers; `starfive_aes_finish_req()` reads auth tags and final IV state and finalizes the crypto-engine request.
- Configuration/registration: three `skcipher_engine_alg` entries and two `aead_engine_alg` entries register `ecb/cbc/ctr(aes)` and `gcm/ccm(aes)` with priority 200 and `CRYPTO_ALG_NEED_FALLBACK`; fallback tfms are the generic `*-lib` implementations and `ccm_base`/`gcm_base`.
- Dependencies: `jh7110-cryp.h` for register layouts and shared device/request structs, crypto engine, GCM helpers, scatterwalk, DMAengine, and polling helpers.
- Integration role: algorithm-family implementation for the common StarFive platform driver. It depends on `starfive_cryp_find_dev()` to bind to a probed device and uses the shared `cryp->engine`.
- Risks: request code mutates `sg_dma_len()` temporarily during DMA submission; AEAD path explicitly falls back for all CCM decryption and for unaligned SG layouts; AAD handling copies associated data into a linear buffer and manually feeds registers, so large/odd AAD cases deserve scrutiny.
- Study notes: the driver prefers hardware for aligned data only; unlike some other drivers here, its fallback decision is per-request and includes AEAD-specific correctness constraints, not just unsupported key sizes.
