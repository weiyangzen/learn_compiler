# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-trng.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-trng.c`
Purpose: exposes hardware true RNG via Linux `hwrng`, separate from the CryptoAPI PRNG. Important symbols: `sun8i_ce_trng_read()` allocates a DMA buffer, rounds length to 32-byte chunks, programs a CE task on flow 3 using `variant->trng`, and copies `max` bytes back; `sun8i_ce_hwrng_register()`/`_unregister()` gate registration on `variant->trng != CE_ID_NOTSUPP`. Dependencies/integration: shares the same flow-3 channel and `rnglock` with PRNG, relies on runtime PM per read, and uses the variant’s `trng_t_dlen_in_bytes` format bit. Risks/study notes: the file itself documents that TRNG v1 support exists but is not reliable; allocation-per-read and flow serialization make this a simple, not high-throughput, path.
