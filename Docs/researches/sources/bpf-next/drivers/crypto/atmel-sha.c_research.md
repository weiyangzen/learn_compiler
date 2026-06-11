# Research: sources/bpf-next/drivers/crypto/atmel-sha.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-sha.c`
- Purpose: Atmel SHA accelerator driver implementing async SHA1/SHA224/SHA256/SHA384/SHA512 and optional HMAC variants, with CPU, PDC, or DMA data paths plus an internal service API for AES authenc.
- Important symbols/configuration: `atmel_sha_reqctx` carries digest state, counters, buffer, DMA address, SG walk state, and mode flags; `atmel_sha_dev` owns queue/tasklets/DMA channel and feature caps; capability detection from `SHA_HW_VERSION` governs SHA224, SHA384/512, UIHV restore, DMA, and HMAC availability.
- Dependencies: Linux `ahash` API, DMAengine, scatterwalk, clock/IRQ/platform glue, SHA constants, and optional `atmel-authenc.h`.
- Integration role: standalone hash provider and the backend for `atmel_sha_authenc_*` helpers consumed by `atmel-aes.c` to implement combined authenc offload.
- Risks: request sequencing is intricate, especially around `SHA_FLAGS_RESTORE`, `SHA_FLAGS_PAD`, `SHA_FLAGS_FINUP`, and async completion; some paths mutate SG lengths for DMA alignment and must restore them; hardware without UIHV cannot safely preserve partial hash state for concurrent requests, and the comments explicitly warn about this limitation.
- Study notes: there are effectively three layers here: normal hash queueing, HMAC precomputation (`ipad`/`opad` hashed in hardware), and the exported authenc bridge that lets AES acquire SHA, preload HMAC state, hash AAD/plaintext, and hand back the digest.
