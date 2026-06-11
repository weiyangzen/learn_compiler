# Research: sources/bpf-next/drivers/crypto/inside-secure/safexcel_cipher.c

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_cipher.c`
Purpose: core symmetric-crypto frontend for the Inside Secure Safexcel/EIP97/EIP197 engine. It translates Linux `skcipher`/`aead` requests into hardware context words, IV/token layouts, DMA-mapped descriptor chains, and result handling.

Important symbols/configuration:
- `struct safexcel_cipher_ctx`: per-TFM state, including algorithm/mode selection, key material, nonce/counter setup, AEAD/hash metadata, and optional fallback AEAD.
- `struct safexcel_cipher_req`: per-request direction, descriptor count, DMA sg counts, and pending context invalidation state.
- `safexcel_skcipher_iv()`, `safexcel_skcipher_token()`, `safexcel_aead_iv()`, `safexcel_aead_token()`: encode hardware token streams; these are the ABI-critical pieces for descriptor programming.
- `safexcel_context_control()`: emits `control0/control1` based on cipher vs AEAD, XCM/HMAC mode, direction, key size, and algorithm.
- `safexcel_send_req()` and result handlers form the common request path for both skcipher and AEAD.
- Large `safexcel_alg_template` table registers many algorithms: AES/DES/3DES/SM4/ChaCha20 skciphers; authenc HMAC combinations; GCM/CCM; RFC4106/RFC4543/RFC4309 IPsec variants; ChaCha20-Poly1305 and ESP variant.

Dependencies:
- Linux crypto APIs: `skcipher`, `aead`, `authenc`, GCM/CCM/XTS helpers, DES/AES/SM4/ChaCha/Poly1305 primitives.
- DMA and scatterlist APIs.
- Safexcel core helpers from `safexcel.h`: ring management, cache invalidation, result checking, completion, HMAC pad precompute.

Integration role:
- This is the algorithm-registration and request-marshalling layer above the ring/descriptor layer.
- It reuses hash infrastructure indirectly through `safexcel_hmac_setkey()` for authenc/HMAC AEADs.
- It supports hardware cache invalidation sequencing when context records are reused.

Risks:
- Token generation is highly mode-specific and easy to break, especially CCM, GMAC, ESP, and ChaCha20-Poly1305 decrypt paths.
- Endianness is delicate: nonce/counter words, AES-expanded keys, GHASH key storage, CCM length fields.
- CBC IV handling mutates request IVs on encrypt/decrypt; bugs here would be hard to spot.
- Zero-length and AAD-only cases require special dummy descriptors/fallbacks.
- Fallback AEADs reuse request-context memory by embedding a subordinate `aead_request`; sizing and callback wiring are critical.
- Several paths explicitly work around hardware quirks, especially SM4 blocksize validation and small/zero-length Chacha/SM4 AEAD cases.

Study notes:
- Best entry path: `safexcel_queue_req()` -> `*_send()` -> `safexcel_send_req()` -> `safexcel_context_control()`/token builder -> result handler.
- Each `*_cra_init()` specializes the generic context by setting `alg`, `mode`, block size, IV policy, auth/hash mode, and fallback behavior.
