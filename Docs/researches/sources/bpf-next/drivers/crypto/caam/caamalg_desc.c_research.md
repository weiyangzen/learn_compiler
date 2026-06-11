# Research: sources/bpf-next/drivers/crypto/caam/caamalg_desc.c

Source group: `group-001225-2bb1eb6fef90`
Grouped report: `Docs/researches/groups/group-001225-2bb1eb6fef90_research.md`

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
