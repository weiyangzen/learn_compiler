# Research: sources/bpf-next/drivers/crypto/sa2ul.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/sa2ul.c`
- Purpose: Texas Instruments K3 SA2UL driver providing skcipher, ahash, and AEAD acceleration through DMA descriptors, security contexts, and command labels.
- Important symbols: `struct sa_req` is the per-operation normalized request; `sa_run()` is the core DMA submission path; `sa_init_sc()` builds and swizzles hardware security contexts; `sa_format_cmdl_gen()` and `sa_update_cmdl()` create/update command labels; `sa_cipher_setkey()`, `sa_sha_setup()`, and `sa_aead_setkey()` build per-transform HW templates.
- Configuration/algorithm surface: `sa_algs[]` registers AES-CBC/ECB, 3DES-CBC/ECB, SHA1/SHA256/SHA512, and `authenc(hmac(sha1|sha256),cbc(aes))`; algorithm availability is gated by `match_data->supported_algos` from OF match entries.
- Dependencies: DMAengine with metadata, DMA pools for security contexts, crypto fallback tfms, SHA software implementations for HMAC ipad/opad preparation and AES inverse-key derivation, runtime PM, and TI SA register definitions from `sa2ul.h`.
- Integration role: this is the main platform driver and hardware abstraction layer. It owns probe/remove, engine enablement, DMA channel selection, child-device linking, algorithm registration, and the generic request submission path used by cipher/hash/AEAD frontends.
- Risks: heavy dependence on precise metadata layout and command label indices; size-based fallback is mandatory because SA2UL is documented here as unsafe for packet lengths 240..255 and limited to `U16_MAX`; request completion depends on DMA callbacks reading metadata back for IV/digest/tag extraction.
- Study notes: the file’s core abstraction is template-based offload. Transform setup precomputes security context + command label once, and each request mainly updates lengths/offsets/IVs before `sa_run()` submits DMA.
