# Research: sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-crypto.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-crypto.c`
- Purpose: skcipher frontend for the Aspeed HACE block, covering AES/DES/3DES ECB/CBC on all supported chips and CTR modes on AST2600.
- Important symbols/configuration: request context `aspeed_cipher_reqctx` carries `enc_cmd` plus fallback request; `aspeed_hace_skcipher_trigger()` writes context and IV, then chooses AST2600 SG mode (`aspeed_sk_start_sg`) versus older bounce-buffer mode (`aspeed_sk_start`); `aspeed_crypto_algs` and `aspeed_crypto_algs_g6` define the registered algorithms.
- Dependencies: `aspeed-hace.h` register bits, Linux `skcipher` internals, `crypto_engine`, scatterlists, DMA mapping, AES/DES helpers (`aes_expandkey`, DES weak-key verification).
- Integration role: invoked from the shared HACE platform driver; it registers algorithms into the crypto API and reuses the common `aspeed_hace_dev` crypto engine/tasklet/IRQ plumbing from `aspeed-hace.c`.
- Risks: AST2500 fallback is only triggered for zero-length or block-misaligned requests, so large aligned requests still rely on the local copy buffer path and its buffer sizing from the shared device setup; SG descriptor building truncates lengths to `u32`; IV save/restore offsets are hardware-layout-sensitive and easy to break if context format changes.
- Study notes: AST2600 path is materially different: it enables `HACE_CMD_DES_SG_CTRL | HACE_CMD_SRC_SG_CTRL | HACE_CMD_AES_KEY_HW_EXP | HACE_CMD_MBUS_REQ_SYNC_EN`, DMA-maps source/destination SGs directly, and completes via `aspeed_sk_transfer_sg()` instead of bounce-buffer copyback.
