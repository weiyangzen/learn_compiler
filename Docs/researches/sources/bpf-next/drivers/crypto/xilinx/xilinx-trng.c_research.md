# Research: sources/bpf-next/drivers/crypto/xilinx/xilinx-trng.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/xilinx/xilinx-trng.c`
Implements an AMD/Xilinx Versal TRNG driver that registers both a crypto RNG (`stdrng`) and an `hwrng` provider, with reseeding performed through `crypto_drbg_ctr_df()` and MMIO programming of the TRNG’s external seed registers. Important code paths are the register helpers, `xtrng_reseed_internal()`, `xtrng_random_bytes_generate()`, the crypto RNG hooks, and the platform probe/remove sequence; dependencies are internal DRBG code, AES DF support, hwrng, MMIO, and platform resources. The biggest visible risk is `xtrng_hwrng_trng_read()` returning the last chunk size/status instead of total bytes read, which looks inconsistent with typical `hwrng.read` semantics; also note the singleton global `xilinx_rng_dev` and the use of a preallocated `aes_enckey` whose initialization is not shown here.
