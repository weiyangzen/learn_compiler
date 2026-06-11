# Research: sources/bpf-next/drivers/mmc/core/crypto.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/crypto.c`
- Purpose: inline-encryption glue for MMC request queues.
- Important symbols: `mmc_crypto_set_initial_state()`, `mmc_crypto_setup_queue()`, and `mmc_crypto_prepare_req()`.
- Dependencies/config: active only when the host advertises `MMC_CAP2_CRYPTO`; uses block crypto APIs and the host’s `crypto_profile`.
- Integration role: reprograms keys after reset, registers the queue with blk-crypto, and propagates per-request crypto context/keyslot into `struct mmc_request`.
- Risks/study notes: small but security-relevant; if host caps or config are missing, encryption plumbing silently does nothing.
