## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial ABI XML fixture for libabigail diff/suppression testing. The visible chunk records 64-bit C89 ABI facts: compilation-unit paths, struct/union/enum layouts, typedefs, pointer/function/array types, exported variables, exported functions, source locations, and ELF symbol IDs.

**Visible structure and configuration:**
- Repeated `<abi-instr version='1.0' address-size='64' ... language='LANG_C89'>` blocks.
- Type graph uses `type-id-*` references, many of which are defined outside this chunk.
- ABI layout details include `size-in-bits`, `layout-offset-in-bits`, visibility, filepath, line/column, and `elf-symbol-id`.
- This chunk covers Linux-style kernel subsystems, mostly `crypto/*`, `crypto/asymmetric_keys/*`, then starts `block/bio.c` and `block/elevator.c`.

**Important visible symbol groups:**
- Block cipher APIs: `ablkcipher_walk_*`, `blkcipher_walk_*`, `skcipher_walk_*`, `crypto_alloc_skcipher`, `crypto_register_skcipher`, `crypto_unregister_skcipher`.
- Hash APIs: `crypto_ahash_*`, `crypto_shash_*`, `crypto_sha1_*`, `crypto_sha256_*`, `crypto_sha512_*`, plus zero-message hash exported arrays.
- Public-key and key-agreement APIs: `crypto_alloc_akcipher`, `crypto_register_akcipher`, `crypto_alloc_kpp`, RSA parse helpers, ECC helpers, ECDH encode/decode helpers.
- Compression/RNG APIs: `crypto_alloc_acomp`, `crypto_register_acomp`, `crypto_register_scomp`, `crypto_alloc_rng`, default RNG management.
- Authenticated/asymmetric key handling: `find_asymmetric_key`, parser registration, `public_key_verify_signature`, X.509 and PKCS#7 parse/verify/trust functions.
- Low-level crypto helpers: `gf128mul_*`, `crypto_aes_set_key`, `crypto_chacha*`, `crypto_poly1305*`, `crypto_nhpoly1305*`.
- Block I/O APIs: `bio_alloc_bioset`, `bio_clone_fast`, `bio_add_page`, `bio_split`, `bioset_init`, bio block-cgroup association helpers.
- The `block/elevator.c` section begins large block-layer layout declarations such as `blk_mq_ctx`, `blk_mq_hw_ctx`, `blk_flush_queue`, `sbitmap`, `blk_mq_tags`, and `rq_qos`.

**Dependencies and integration role:**
- This is not implementation code; it is ABI metadata consumed by ABI tooling.
- Integration depends on stable type IDs and cross-references across the full XML file.
- Source paths embedded in the XML point to kernel headers and C files, but only their ABI-derived declarations are visible here.
- ELF symbol IDs make this relevant to binary compatibility tests, especially exported function/variable changes and struct layout changes.

**Risks:**
- The chunk is partial: referenced types such as `type-id-73`, `type-id-2354`, `type-id-5196`, and many others may be defined elsewhere.
- Any manual edit to sizes, offsets, names, or type IDs could invalidate ABI comparison expectations.
- Anonymous structs/unions and bitfield-like offsets in block-layer structs are sensitive; small layout changes may alter test behavior.
- Large exported struct layouts, especially `skcipher_alg`, `ahash_alg`, `shash_alg`, `akcipher_alg`, `kpp_alg`, and `blk_mq_hw_ctx`, are high-signal ABI surfaces.

**Study notes:**
- Treat this file as a generated or captured ABI snapshot, not as hand-authored source.
- When debugging test failures, compare symbol-level changes first, then follow referenced `type-id-*` chains.
- For suppression-test work, exported symbols with `elf-symbol-id` and public struct member layout are the likely comparison targets.
- The visible chunk is a dense map of crypto/block ABI surfaces and should be read alongside the surrounding XML before drawing conclusions about complete type definitions.
