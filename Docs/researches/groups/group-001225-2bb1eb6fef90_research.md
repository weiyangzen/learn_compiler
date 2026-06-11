## `sources/bpf-next/drivers/crypto/caam/caamalg_desc.c`

Purpose: builds CAAM shared/job descriptors for AEAD, skcipher, GCM/GMAC, RFC4106/4543, ChaCha20-Poly1305, XTS, and protected-blob decapsulation. This file is descriptor microcode construction, not request submission.

Important symbols/configuration:
- Helpers `aead_append_src_dst()`, `skcipher_append_src_dst()` encode the common FIFO read/write pattern between request source/destination buffers.
- `append_dec_op1()` is AES-specific decrypt handling: when the descriptor is shared it may emit a second operation with `OP_ALG_AAI_DK`; non-AES takes the plain decrypt path.
- `init_sh_desc_key_aead()` centralizes shared-descriptor header setup, auth/cipher key loading, RFC3686 nonce handling, and `HDR_SAVECTX`.
- Public builders split by mode/protocol: `cnstr_shdsc_aead_*`, `cnstr_shdsc_gcm_*`, `cnstr_shdsc_rfc4106_*`, `cnstr_shdsc_rfc4543_*`, `cnstr_shdsc_chachapoly()`, `cnstr_shdsc_skcipher_*`, `cnstr_shdsc_xts_*`, plus job descriptors `cnstr_desc_skcipher_enc_dec()` and `cnstr_desc_protected_blob_decap()`.

Dependencies:
- Heavily relies on descriptor DSL/macros from `desc_constr.h` and CAAM opcode/constants from included driver headers.
- Consumes `struct alginfo` fields such as `algtype`, `keylen`, `plain_keylen`, `key_inline`, `key_virt`, `key_dma`, `protected_key_dma`, `key_cmd_opt`.
- Uses hardware-era gates (`era < 3`, `era < 6`) and QI-specific branches (`is_qi`).
- Protected blob logic depends on `KEYMOD` and `CAAM_BLOB_OVERHEAD`.

Integration role:
- Supplies the descriptor blobs later stored in `caam_ctx.sh_desc_enc/dec` and pushed into driver contexts by QI/front-end code.
- Encodes ABI-level assumptions for key layout: RFC3686 appends nonce to AES key; RFC4106/4543 append salt; ChaCha20-Poly1305 IPsec mode distinguishes IV shape by `ivsize`.
- Handles CAAM hardware quirks directly, including self-patching around missing `MOVE_LEN` support and erratum-specific sequencing.

Risks:
- Descriptor length/offset assumptions are brittle: the self-patching `append_move()` sequences require exact spacing, including the inserted NOP/jump padding.
- `ctx1_iv_off` and RFC-specific counter/nonce offsets are easy to misuse; wrong offsets silently break IV/counter state.
- Key loading policy changes by era and inline-vs-DMA selection; callers must ensure `alginfo` addresses and lengths are coherent.
- XTS hardcodes a large sector size (`BIT(15)`) to disable hardware segmentation, which is a deliberate semantic tradeoff.
- Some builders always inline keys (`append_key_as_imm`), so descriptor sizing and key material placement matter for correctness and exposure.

Study notes:
- Read this as a catalog of CAAM execution templates: first header/key setup, then operation selection, then FIFO math for AAD/payload/ICV.
- The main branch dimensions are protocol family, encrypt vs decrypt, QI vs non-QI, RFC3686/non-RFC3686, generated-IV vs supplied-IV, and SEC era.
- `print_hex_dump_debug()` at the end of each builder is useful for correlating source logic with emitted descriptor words.

## `sources/bpf-next/drivers/crypto/caam/caamalg_desc.h`

Purpose: public descriptor-builder interface and descriptor size bookkeeping for the CAAM algorithm layer.

Important symbols/configuration:
- Length macros such as `DESC_AEAD_*`, `DESC_QI_*`, `DESC_GCM_*`, `DESC_RFC4106_*`, `DESC_RFC4543_*`, `DESC_SKCIPHER_*` define expected descriptor word budgets in `CAAM_CMD_SZ` units.
- `DESC_AEAD_CTR_RFC3686_LEN` accounts for extra nonce/counter setup when RFC3686 is used.
- `KEYMOD` is the fixed modifier string for protected blob decapsulation.
- Declares all exported builders from `caamalg_desc.c`, split into shared descriptors and job descriptors.

Dependencies:
- Assumes CAAM command sizing macros/types are available before inclusion.
- Used by code that sizes descriptor buffers and runs `desc_inline_query()`.

Integration role:
- This header is the contract between descriptor construction and higher-level driver code such as the QI backend.
- Its size macros directly feed stack/array sizing and inline-key feasibility decisions; e.g. QI code derives `DESC_MAX_USED_BYTES` from `DESC_QI_AEAD_GIVENC_LEN`.

Risks:
- These constants must stay synchronized with the actual instruction counts in `caamalg_desc.c`; drift causes undersized buffers or incorrect inline-query decisions.
- `KEYMOD` is effectively protocol ABI for protected-key blob handling; changing it would break compatibility.

Study notes:
- Treat the macros as capacity planning metadata for descriptor emission.
- The QI-specific lengths are especially important because hardware descriptor buffers are size-limited.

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
