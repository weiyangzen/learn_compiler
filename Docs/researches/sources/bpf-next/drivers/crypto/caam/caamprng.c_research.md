# Research: sources/bpf-next/drivers/crypto/caam/caamprng.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamprng.c`
- Purpose: exposes the CAAM/SEC4 RNG block as a Linux `crypto_rng` algorithm named `stdrng`/`prng-caam`, with generate and reseed paths backed by job-ring descriptors.
- Important symbols: `caam_prng_generate()` allocates a JR, DMA-maps a temporary buffer, builds a descriptor with `append_operation(...OP_ALG_ALGSEL_RNG...)` plus `append_fifo_store(...FIFOST_TYPE_RNGSTORE)`, waits on `completion`, then copies into caller memory. `caam_prng_seed()` is really a reseed trigger and rejects nonzero seed length.
- Dependencies: crypto RNG API (`struct rng_alg`), JR transport (`caam_jr_alloc/free/enqueue`), descriptor helpers from `desc_constr.h`, CAAM error translation via `caam_jr_strstatus()`, and hardware capability detection via `caam_drv_private`/register reads.
- Integration role: registered once globally through `caam_prng_register()` from the broader CAAM stack after controller probing confirms an RNG instance exists; `caam_prng_unregister()` only unregisters if `registered` was set.
- Risks: descriptor and DMA lengths use `dlen` while the bounce buffer is allocated at `aligned_dlen`; that is safe for allocation size but worth tracking for cache-coherency assumptions. `src`/`slen` in `generate()` are unused by design. `cra_ctxsize` advertises `struct caam_prng_ctx`, but the implementation uses stack-local contexts instead of TFM context storage.
- Study notes: compare this crypto-API RNG path with `caamrng.c` to understand why one serves `crypto_rng` consumers and the other serves `hw_random`.
