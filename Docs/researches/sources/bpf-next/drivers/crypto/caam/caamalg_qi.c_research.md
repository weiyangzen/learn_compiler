# Research: sources/bpf-next/drivers/crypto/caam/caamalg_qi.c

Source group: `group-001225-2bb1eb6fef90`
Grouped report: `Docs/researches/groups/group-001225-2bb1eb6fef90_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamalg_qi.c`

Purpose: implements the Linux crypto API front-end for CAAM over the QI backend. It manages per-transform state, key setup, descriptor selection, DMA/scatter-gather packaging, asynchronous submission, completion, and algorithm registration.

Important symbols/configuration:
- `struct caam_alg_entry` captures hardware algorithm encoding and mode flags: `class1_alg_type`, `class2_alg_type`, `rfc3686`, `geniv`, `nodkp`.
- `struct caam_ctx` is the per-session core: prebuilt shared descriptors, key buffer/DMA mapping, `alginfo` records, auth size, lazy-initialized `drv_ctx[ENCRYPT/DECRYPT]`, and XTS fallback state.
- `aead_set_sh_desc()`, `gcm_set_sh_desc()`, `rfc4106_set_sh_desc()`, `rfc4543_set_sh_desc()` decide inline-vs-DMA key embedding and call the builders from `caamalg_desc.c`.
- `aead_setkey()` handles authenc key splitting, DKP-era behavior, DMA syncing, and live driver-context updates.
- `skcipher_setkey()`/mode-specific wrappers build encrypt/decrypt shared descriptors; `xts_skcipher_setkey()` also configures software fallback.
- `aead_edesc_alloc()` and `skcipher_edesc_alloc()` build QMan SG tables, map IV/assoclen/data, and populate `caam_drv_req`.
- `get_drv_ctx()` lazily allocates a hardware driver context per direction under `ctx->lock`.
- `driver_algs[]` and `driver_aeads[]` declare the exported crypto algorithms; `caam_qi_algapi_init()` filters them against device capabilities and registers them.

Dependencies:
- CAAM internals: job ring allocation, QI enqueue, driver-context init/update/release, descriptor constructors, key-splitting helpers, status decoding.
- Linux crypto API: `crypto_aead`, `crypto_skcipher`, authenc/GCM/RFC4106 validators, fallback skcipher API, async completion.
- DMA/QMan SG helpers and hardware capability registers.

Integration role:
- This is the runtime glue between crypto API requests and the descriptor microcode from `caamalg_desc.c`.
- Lifecycle is: transform init (`caam_*_init`) -> key/authsize setup -> shared descriptor generation -> lazy `drv_ctx` init on first request -> edesc DMA packaging -> `caam_qi_enqueue()` -> completion callback -> unmap and complete request.
- Capability probing in `caam_qi_algapi_init()` ensures only device-supported algorithms are registered, including digest-size limits and LP/AES-GCM exclusions.

Risks:
- DMA/unmap paths are complex and asymmetric for in-place vs out-of-place requests; failure handling must preserve map/unmap pairing.
- Descriptor inline decisions depend on static size macros and `desc_inline_query()`; mismatches can surface as invalid descriptor layouts.
- `aead_setkey()` only zeroes the temporary extracted-key struct, not `ctx->key`, which is expected because the session retains key material, but it is still sensitive.
- XTS behavior is split: hardware fallback is forced for unsupported key sizes and for some IV patterns on older eras (`era <= 8`), so semantics depend on runtime platform.
- Request handling is fully async and may return `-EAGAIN` on congestion or `-EINPROGRESS` on successful submission; callers must follow crypto API async rules.
- `get_drv_ctx()` stores `ERR_PTR` in `ctx->drv_ctx[type]` if init fails, so later users rely on `IS_ERR()` checks rather than retrying cleanly.

Study notes:
- The key path is the best place to start: it determines descriptor contents and whether DKP/split-key generation is used.
- Then trace one request path end-to-end: `*_encrypt/decrypt` -> `*_edesc_alloc` -> `caam_qi_enqueue` -> `*_done`.
- The large `driver_aeads[]`/`driver_algs[]` tables are mostly data; the real control logic is in descriptor setup, DMA packaging, and capability filtering.
