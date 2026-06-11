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
