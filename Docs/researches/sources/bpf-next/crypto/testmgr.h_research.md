# Research: sources/bpf-next/crypto/testmgr.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/crypto/testmgr.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00005-of-00006_research.md` |
| 6 | 1310720-1471705 | `Docs/researches/chunks/sources/bpf-next/crypto/testmgr.h/chunk-4da4836c10a3-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4da4836c10a3-00001-of-00006`

## `sources/bpf-next/crypto/testmgr.h`

This header is a data-heavy part of the kernel crypto self-test framework. In the visible chunk it defines the core test-vector record types, a few helper macros/constants, and a very large catalog of static `*_tv_template[]` fixtures for asymmetric crypto, KPP/DH/ECDH, and many hash/HMAC algorithms. It is not algorithm implementation code; its role is to provide canonical inputs, expected outputs, and expected error paths for whatever test runner consumes these tables.

Important symbols and configuration visible here:
- `MAX_IVLEN` sets a shared IV-size cap (`32`) for symmetric/AEAD test infrastructure.
- `struct hash_testvec`, `cipher_testvec`, `aead_testvec`, `drbg_testvec`, `akcipher_testvec`, `sig_testvec`, and `kpp_testvec` define the per-algorithm test contract. Common fields encode raw buffers, sizes, expected errors, FIPS skip flags, public/private-key expectations, and whether key generation is part of the test (`genkey`).
- `sig_testvec.algo` uses `enum OID`, and ECC-related signature sizes use `ECC_MAX_BYTES`, tying this header to OID and ECC internals.
- `be64_to_cpua(...)` is an endian-normalization macro for embedding big-endian 64-bit words into byte arrays while still matching CPU layout; many ECDSA signature fixtures use it.
- Build/configuration branches materially change the compiled test corpus:
  - `#ifndef CONFIG_CRYPTO_FIPS` excludes some RSA vectors in FIPS builds.
  - `#ifdef CONFIG_CPU_BIG_ENDIAN` changes signature literal layout.
  - `#ifdef __LITTLE_ENDIAN` / `#else` alter serialized KPP secret headers for DH/ECDH parameter blobs.
  - `__maybe_unused` marks some FFDHE template arrays as conditionally consumed.

Dependencies and integration role visible from the chunk:
- Includes `linux/oid_registry.h` for OID constants and `crypto/internal/ecc.h` for ECC size definitions.
- The data is organized exactly for a separate test harness to iterate over by algorithm family: RSA/PKCS#1, ECDSA in raw/X9.62/P1363 encodings, EC-RDSA/GOST, classic DH, FFDHE groups, ECDH on P-192/P-256/P-384, then hash/HMAC suites such as MD4, MD5, RIPEMD-160, SHA-1/2/3, Streebog, and SM3.
- KPP fixtures encode provider-facing “secret” blobs, not just mathematical secrets. That suggests the consumer expects ABI-stable serialized parameter formats, so these tables also act as interface regression tests.

Risks and sharp edges in the visible code:
- The file is highly error-prone to edit: a single byte, size field, or conditional-endian encoding mistake would silently invalidate vectors.
- FIPS gating means coverage differs by build; debugging failures requires checking whether a vector is compiled in or deliberately skipped.
- The KPP `secret` buffers are serialized metadata plus payload, so the declared `*_size` fields and the embedded length fields must stay in sync.
- ECDSA fixtures appear in multiple encodings (raw limb layout, X9.62 DER, P1363), so consumers must select the matching table/decoder.
- Several structs allow expected errors (`setkey_error`, `crypt_error`, `digest_error`); tests are not all “success path” vectors, so callers must distinguish negative tests from implementation bugs.

Study notes:
- Treat this file as the source of truth for crypto self-test fixtures and ABI-format expectations, not for crypto logic.
- Start by mapping each `*_tv_template[]` array to the corresponding struct type and encoding style.
- Pay special attention to how endianness macros and `CONFIG_CRYPTO_FIPS` alter compiled data; many apparent byte-order oddities are intentional.
- This chunk is partial: it ends mid-way through the SHA-384 section, so any inventory of all vectors in `testmgr.h` would be incomplete from the provided view alone.

### Chunk 2: `chunk-4da4836c10a3-00002-of-00006`

## `sources/bpf-next/crypto/testmgr.h`

This chunk is a large middle slice of the crypto self-test catalog: it defines `static const` known-answer vectors for hash, HMAC, MAC, block-cipher, stream-like counter, tweakable-storage, and AEAD tests. The data is provenance-tagged in comments to standards and tool sources such as NIST SP 800-38B, RFC2202/RFC2286/RFC4231, OpenSSL, Crypto++, RFC8998, and the SM4 draft RFC, so the file is serving as test data rather than executable crypto logic.

Important symbols visible here are the template arrays keyed by test type: `sha512_tv_template`, `wp512_tv_template`/`wp384_tv_template`/`wp256_tv_template`, many `hmac_*_tv_template` arrays, `aes_*mac*`, `des*`, `bf_*`, `tf_*`, `serpent_*`, `sm4_*`, and `sm4_gcm_tv_template`. The records use multiple struct shapes already defined elsewhere in the file: `struct hash_testvec`, `struct cipher_testvec`, and `struct aead_testvec`. Fields visible in use include `plaintext`/`ptext`, `digest`/`ctext`, `psize`/`plen`/`len`, `key`/`ksize`/`klen`, `iv`, `iv_out`, `assoc`, `alen`, `setkey_error`, `wk`, and `fips_skip`. Shared literals like `zeroed_string` and error code `-EINVAL` are dependencies from surrounding code.

Integration-wise, this chunk looks like the backing dataset consumed by the kernel crypto test manager to validate many algorithm implementations and modes with the same harness. It covers both success cases and policy/behavior cases: weak and semi-weak DES keys are expected to fail with `setkey_error = -EINVAL`; some HMAC cases are marked `fips_skip = 1`; counter/CBC/XTS/LRW/GCM/CTS vectors include `iv_out` or tags embedded in `ctext`, which lets the harness verify stateful mode behavior, not just one-shot block output.

Main risks are maintenance and data-integrity risks, not algorithmic control-flow risks. The tables are huge, repetitive, and easy to corrupt via off-by-one sizes, wrong literal concatenation, or mismatched `len`/`psize` versus byte strings. This chunk also mixes standard-source vectors with “Generated with Crypto++” material, so reproducibility depends on preserving exact byte encodings. The SM4/AEAD tail is visibly incomplete in this chunk, so any analysis of array termination or later entries would be speculative. Study notes: follow the naming convention `algorithm[_mode]_tv_template`, watch how comments document authoritative sources, and pay attention to special metadata fields (`wk`, `setkey_error`, `fips_skip`, `iv_out`) because they reveal what the test harness expects beyond plain ciphertext equality.

### Chunk 3: `chunk-4da4836c10a3-00003-of-00006`

## `sources/bpf-next/crypto/testmgr.h` (chunk `chunk-4da4836c10a3-00003-of-00006`)

This chunk is a large, data-only portion of the crypto test corpus. It defines `static const` arrays of `aead_testvec`, `hash_testvec`, and `cipher_testvec` instances for symmetric ciphers, MACs, AEAD constructions, and block-mode variants. The visible role is to provide known-answer tests and edge-case vectors for a test harness elsewhere in `testmgr.h`/the crypto self-test path.

Important symbols and patterns:
- `sm4_ccm_tv_template`: AEAD vectors for SM4-CCM, including RFC 8998 material and generated cases with varying `assoc`/`alen`, empty plaintext, and a very large 719-byte plaintext case.
- `sm4_cbcmac_tv_template`, `sm4_cmac128_tv_template`, `sm4_xcbc128_tv_template`: SM4 MAC validation sets using `hash_testvec`.
- `cast6_*_tv_template`: CAST6 vectors for raw block mode plus `cbc`, `ctr`, `lrw`, and `xts`; visible fields include `iv`, `iv_out`, and long generated plaintext/ciphertext streams.
- `aes_tv_template`, `aes_cbc_tv_template`, `aes_ctr_tv_template`, `aes_ctr_rfc3686_tv_template`, `aes_lrw_tv_template`, `aes_xts_tv_template`: AES known-answer vectors from FIPS, NIST SP800-38A, RFC 3686, RFC 3602, IEEE P1619/XTS, plus generated long-stream cases.
- Many `hmac_<hash>_<cipher>_*_tv_temp` arrays: authenticated-encryption style test vectors combining HMAC with AES-CBC, AES-CTR RFC3686, DES-CBC, DES3-EDE-CBC, and `ecb_cipher_null`.
- Endianness-dependent key preambles under `#ifdef __LITTLE_ENDIAN`: these encode metadata bytes such as “rta length”, “rta type”, and encryption key length inside the key blob for authenc-style algorithms.
- Shared field conventions: `klen`, `plen`, `clen`, `alen`, `iv_out`, `fips_skip`, and helpers like `zeroed_string`.

Dependencies and integration role:
- Depends on struct layouts defined earlier in the file: `cipher_testvec`, `hash_testvec`, `aead_testvec`.
- Depends on compile-time endianness via `__LITTLE_ENDIAN`.
- Depends on shared constants/helpers such as `zeroed_string`.
- The arrays are designed for a table-driven crypto validation path: the harness can select a template by algorithm/mode and compare encrypt/decrypt/MAC outputs exactly, including IV post-state (`iv_out`) and auth tag layout.

Risks and noteworthy details:
- The authenc-style `key` blobs are not plain keys; they embed algorithm metadata and are endian-sensitive. Misreading them as raw key bytes would break tests.
- `clen` often includes ciphertext plus tag length, while `plen` excludes tag/AAD. Consumers must handle AEAD lengths carefully.
- `iv_out` is meaningful for stateful modes like CBC/CTR and should be validated, not ignored.
- Some vectors deliberately exercise boundary behavior: zero-length plaintext, empty AAD, long payloads, wrap-around counters, and sector/tweak-based disk modes (`LRW`, `XTS`).
- `fips_skip = 1` on at least one XTS case indicates conditional exclusion in FIPS contexts.
- Several vectors are sourced from standards (`FIPS-197`, `RFC 3602`, `RFC 3686`, `SP800-38A`, RFC 8998) while others are “Generated with Crypto++” or “Generated from TF test vectors”; provenance matters when tracing mismatches.

Study notes:
- This chunk is best read as a catalog of algorithm coverage rather than executable logic.
- The visible progression shows how the test manager validates both primitive correctness and mode-specific state handling across legacy ciphers (DES/3DES, CAST6), SM4, and AES.
- For authenc vectors, note the recurring layout: metadata-prefixed `key`, `assoc` carrying IV or packet header bytes, then `ctext` storing ciphertext concatenated with HMAC/tag bytes.
- For storage modes (`LRW`, `XTS`), the `iv` acts as sector/tweak input rather than a conventional nonce.

### Chunk 4: `chunk-4da4836c10a3-00004-of-00006`

This chunk is a large mid-file slice of `crypto/testmgr.h` containing static test-vector tables for the kernel crypto self-test framework. It is data-heavy rather than algorithmic code: `static const` arrays of `struct aead_testvec`, `struct cipher_testvec`, `struct hash_testvec`, and `struct drbg_testvec` define known-answer tests, protocol-compatibility vectors, and some negative/verification-failure cases.

**Purpose**
- Supplies reference inputs/outputs for many crypto primitives and protocol profiles.
- Covers AEAD modes (`aes_gcm_tv_template`, `aes_gcm_rfc4106_tv_template`, `aes_gcm_rfc4543_tv_template`, `aes_ccm_tv_template`, `aes_ccm_rfc4309_tv_template`, `rfc7539_tv_template`, `rfc7539esp_tv_template`, `aegis128_tv_template`).
- Covers DRBG validation (`drbg_pr_*`, `drbg_nopr_*`) with entropy/additional-input/personalization permutations.
- Covers classic and modern block/stream ciphers and modes (`cast5*`, `arc4_tv_template`, `tea_tv_template`, `xtea_tv_template`, `xeta_tv_template`, `khazad_tv_template`, `anubis*`, `camellia*`, `seed_tv_template`, `aria*`, `fcrypt_pcbc_tv_template`).
- The chunk starts in the middle of a prior large vector (`.ctext`, `.len = 4100`), so that specific enclosing template cannot be identified from this slice alone.

**Important symbols and visible schema**
- Common fields:
  - AEAD: `.key`, `.klen`, `.iv`, `.assoc`, `.alen`, `.ptext`, `.plen`, `.ctext`, `.clen`, sometimes `.novrfy`.
  - Cipher: `.key`, `.klen`, `.iv`, `.iv_out`, `.ptext`, `.ctext`, `.len`.
  - Hash/CMAC: `.key`, `.plaintext`, `.digest`, `.ksize`, `.psize`.
  - DRBG: `.entropy`, `.entropylen`, `.entpra`, `.entprb`, `.entprlen`, `.addtla`, `.addtlb`, `.addtllen`, `.pers`, `.perslen`, `.expected`, `.expectedlen`.
- `zeroed_string` is reused for all-zero buffers.
- `iv_out` is notable: these vectors validate post-operation IV/counter/chaining state, not just ciphertext.
- `.novrfy = 1` marks intentional failure/non-verify cases, especially in RFC4543/GCM-SIV-style integrity checks.
- Comments cite provenance: RFC 3610, RFC 4106, RFC 4309, RFC 7539, FIPS CAVS, NIST SP800-90A/ACVP, Crypto++, SUPERCOP.

**Dependencies and integration role**
- Depends on struct definitions and the crypto test runner elsewhere in `testmgr` infrastructure; this file is essentially a registry of fixtures.
- Strong protocol coupling is visible:
  - RFC 4106/4543/4309 vectors encode ESP-specific AEAD layouts.
  - DRBG vectors mirror NIST conformance workflows, including prediction-resistance vs non-PR branches.
  - Camellia/CAST5/ARIA mode tables exercise CBC/CTR/XTS/LRW/CMAC handling, not just raw block encryption.
- Integration-wise, these tables let the kernel validate both generic algorithm implementations and mode wrappers against standardized outputs.

**Risks**
- Very high maintenance burden: one-byte mistakes in long hex strings are hard to review.
- Partial-file readability is poor; mis-associating comments with later tables is easy.
- Protocol variants are easy to misuse:
  - RFC4106 vs RFC4543 vs RFC4309 differ in nonce/AAD expectations.
  - DRBG vectors distinguish PR vs non-PR and optional personalization/additional input.
- `iv_out` expectations imply stateful semantics; implementations that only compare ciphertext may falsely pass incomplete tests.
- Negative vectors (`.novrfy`) must be handled carefully so failures are expected rather than reported as regressions.
- Legacy algorithms here (`ARC4`, TEA family, FCrypt, etc.) are test coverage, not endorsements.

**Study notes**
- This chunk is best read as coverage taxonomy, not business logic.
- The visible file organization groups vectors by primitive/mode family and often by standards document.
- If tracing kernel crypto support breadth, this slice shows the self-test layer spans:
  - AEAD/protocol suites
  - deterministic/random generator validation
  - block modes and IV-state behavior
  - legacy compatibility algorithms
  - modern authenticated encryption and MACs
- For implementation work, the most useful tables are usually the shorter RFC-derived ones first; the very large generated vectors are better for regression robustness than for manual reasoning.

### Chunk 5: `chunk-4da4836c10a3-00005-of-00006`

## `sources/bpf-next/crypto/testmgr.h`

This chunk is a data-heavy portion of the kernel crypto test vector catalog. It is almost entirely `static const` test templates that encode known-answer tests for symmetric ciphers and AEAD modes, with one truncated tail from a preceding array and then full definitions for ARIA CTR/GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum variants.

**Important symbols and configuration**
- `aria_ctr_tv_template[]`: `struct cipher_testvec` cases for ARIA in CTR mode. Visible coverage spans `klen` 16/24/32 and many plaintext lengths.
- `aria_gcm_tv_template[]`: `struct aead_testvec` cases for ARIA-GCM with `.assoc/.alen`, `.plen`, and `.clen`, showing authenticated-encryption coverage.
- `chacha20_tv_template[]`: ChaCha20 vectors, including RFC7539-labeled cases and a very long “self-made” stream test (`.len = 1281`).
- `xchacha20_tv_template[]`: XChaCha20 vectors sourced from libsodium and draft/IETF material, including derived vectors and long-stream cases.
- `xchacha12_tv_template[]`: same pattern as XChaCha20 but for the reduced-round XChaCha12 variant, with a comment stating ciphertexts were recomputed using a modified libsodium.
- `adiantum_xchacha12_aes_tv_template[]` and `adiantum_xchacha20_aes_tv_template[]`: Adiantum test vectors using `struct cipher_testvec`, with comments attributing vectors to Google’s Adiantum repository.
- Common fields visible across templates: `.key`, `.klen`, `.iv`, `.ptext`, `.ctext`, `.len`, and for AEAD `.assoc`, `.alen`, `.plen`, `.clen`.

**Dependencies and integration role**
- Depends on visible test-vector struct layouts: `struct cipher_testvec` and `struct aead_testvec`.
- Integration is purely data-driven in this chunk: these arrays are meant to be consumed by a separate crypto test harness elsewhere in the file or subsystem.
- Comments tie vectors to external standards/tools: RFC7539, libsodium, an XChaCha draft, and Google Adiantum. That matters for traceability and regression checking.

**Risks**
- Extremely large inline hex blobs are error-prone to edit or review manually; a one-byte mistake silently invalidates a test.
- The file is header-based and `static const`, so it likely duplicates large binary blobs into compilation units that include it; that trades runtime simplicity for build-size cost.
- Some vectors are explicitly “derived” or “self-made,” so maintainers must preserve the derivation rationale in comments; otherwise provenance becomes hard to audit.
- The chunk begins mid-array, so any local reasoning about the immediately preceding template is incomplete.

**Study notes**
- ARIA coverage here is mode-focused: CTR and GCM, with broad length and key-size variation.
- ChaCha-family coverage checks both canonical standard vectors and long-stream behavior, which is useful for counter/position handling bugs.
- XChaCha vectors emphasize extended nonce handling; the visible IVs are larger than standard ChaCha20 nonces.
- Adiantum cases are especially valuable because they exercise a composed construction rather than a single primitive, increasing integration-test value.

### Chunk 6: `chunk-4da4836c10a3-00006-of-00006`

## `sources/bpf-next/crypto/testmgr.h` (chunk)

Purpose: this chunk is a data-heavy portion of the kernel crypto test vector catalog. It defines static golden inputs/outputs for symmetric ciphers, AEAD constructions, hash functions, checksums, and compression codecs. The visible code is declarative rather than algorithmic: it exists to drive generic test harnesses elsewhere.

Important symbols and configuration:
- `struct comp_testvec` plus `#define COMP_BUF_SIZE 512` define a fixed-size container for compression/decompression vectors with `inlen`, `outlen`, `input`, and `output`.
- `cts_mode_tv_template[]` supplies RFC 3962 CTS-mode cipher vectors across edge lengths around AES block boundaries.
- Compression vectors: `deflate_*`, `lzo_*`, `lzorle_*`, `lz4_*`, `lz4hc_*`, `zstd_*`; each has separate comp/decomp templates rather than assuming byte-for-byte symmetry of framed outputs.
- Checksum/hash vectors: `crc32_tv_template[]`, `crc32c_tv_template[]`, `xxhash64_tv_template[]`.
- `blake2_ordered_sequence` is a reusable 0x00..0xff byte corpus; it feeds `blake2b_160/256/384/512_tv_template[]` for keyed and unkeyed cases at multiple message lengths.
- ESSIV coverage: `essiv_aes_cbc_tv_template[]` and `essiv_hmac_sha256_aes_cbc_tv_temp[]`.
- Wide-block / stream-like AES modes: `aes_xctr_tv_template[]`, `aes_hctr2_tv_template[]`.
- Kerberos/RFC vectors: `krb5_test_aes128_cts_hmac_sha256_128[]`, `krb5_test_aes256_cts_hmac_sha384_192[]`, `krb5_test_camellia_cts_cmac[]`.
- Endianness-sensitive packing is handled by `AUTHENC_KEY_HEADER(enckeylen)` and earlier `#ifdef __LITTLE_ENDIAN` blocks that serialize `rtattr`/authenc key headers directly into the test key blob.

Dependencies and integration role:
- All visible arrays depend on shared test-vector structs already defined elsewhere in the header or included before this chunk: `cipher_testvec`, `hash_testvec`, and `aead_testvec`.
- The ESSIV/AEAD/Kerberos vectors encode composite keys exactly as the kernel crypto API expects, including metadata headers and concatenated auth/encryption subkeys; this makes them ABI-shaping fixtures for tests of authenc-style interfaces.
- Several vectors cite external specs or generators in comments: RFC 3962, RFC 8009, RFC 6803, and Google’s `hctr2` generator. That anchors expected behavior to external standards rather than implementation-specific output.

Risks and gotchas:
- The authenc/Kerberos key blobs are fragile: a wrong byte order, header length, or subkey order will fail tests even if the primitive implementations are correct.
- `COMP_BUF_SIZE` is only 512, so this helper struct is meant for bounded canned vectors, not arbitrary codec stress cases.
- Some codec vectors intentionally use different encoded bytes between compression and decompression datasets for the “same” plaintext family; test maintainers should not assume encoder output canonicalization.
- The chunk starts mid-initializer, so at least one preceding symbol is truncated from view; any edits here need surrounding-context verification to avoid breaking array boundaries.
- This header is very large and literal-heavy; accidental whitespace or escape-sequence edits are high risk because failures will appear as opaque digest/ciphertext mismatches.

Study notes:
- Treat this file as the source of truth for expected wire-format behavior, especially where composite keys or unusual modes are involved.
- The best way to read it is by family: boundary-sensitive block modes (CTS), compression codecs, checksum/hash suites, ESSIV/authenc packaging, then modern AES modes (`xctr`, `hctr2`) and Kerberos constructions.
- The visible patterns show that the test manager values edge lengths heavily: 0, 1, 7, 15, 16, 17, 31, 32, 48, 64, 128, 255, 256, 512, and large fixed messages recur across algorithms.
