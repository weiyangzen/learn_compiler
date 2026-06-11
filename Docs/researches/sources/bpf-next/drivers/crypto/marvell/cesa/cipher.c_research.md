# Research: sources/bpf-next/drivers/crypto/marvell/cesa/cipher.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/marvell/cesa/cipher.c`
- Purpose: DES/3DES/AES skcipher implementations for Marvell CESA, supporting both direct SRAM and TDMA-backed async execution.
- Important symbols: context types `mv_cesa_des_ctx`, `mv_cesa_des3_ctx`, `mv_cesa_aes_ctx`; request ops table `mv_cesa_skcipher_req_ops`; standard-path functions `mv_cesa_skcipher_std_step()`/`_process()`; DMA-chain builder `mv_cesa_skcipher_dma_req_init()`; algorithm registrations for `ecb/cbc` DES, 3DES, and AES.
- Dependencies: `cesa.h`, Linux AES/DES helpers, DMA mapping API, and the core queueing/TDMA helpers from other CESA files.
- Integration role: installed by `mv_cesa_add_algs()` in `cesa.c`; transforms Linux skcipher requests into CESA descriptors, SRAM contents, or TDMA chains.
- Risks: only block-aligned `cryptlen` is accepted; DMA init and cleanup paths are multi-step and easy to leak on partial failure; IV handling depends on completion logic copying updated IVs back from SRAM or the last DMA op context.
- Study notes: AES decryption uses the expanded decrypt schedule from `crypto_aes_ctx`; the standard path rewrites only the descriptor after the first chunk when `skip_ctx` becomes true.
