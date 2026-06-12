# Chunk Research: chunk_9032c73bd08a_0006

Source: `sources/linux/crypto/testmgr.h`  
Line range: 33820-38163

## Scope

This chunk is the final segment of `testmgr.h`. It contains static Linux crypto self-test fixtures: the tail of an earlier cipher vector table, complete tables for CTS, compression, CRC/xxhash, ESSIV, BLAKE2b, AES-XCTR/HCTR2, and Kerberos AEAD modes, plus the header guard close. There are no executable test routines here; control is data-driven through `struct cipher_testvec`, `struct hash_testvec`, `struct aead_testvec`, and the locally declared `struct comp_testvec`.

## APIs And Data Contracts

- `cts_mode_tv_template[]` at lines 34121-34215 is a `struct cipher_testvec` array for CTS mode using RFC3962-derived AES-CTS cases. It uses `.key`, `.klen`, `.ptext`, `.ctext`, and `.len`, with plaintext sizes around block boundaries: 17, 31, 32, 47, 48, and 64 bytes.
- `COMP_BUF_SIZE` and `struct comp_testvec` at lines 34220-34226 define this chunk's local compression fixture format: fixed 512-byte `input` and `output` buffers plus `inlen` and `outlen`. Compression vectors use embedded string literals and binary byte strings, so consumers must obey explicit lengths rather than C string termination.
- Compression tables include `deflate_comp_tv_template[]`, `deflate_decomp_tv_template[]`, `lzo_comp_tv_template[]`, `lzo_decomp_tv_template[]`, `lzorle_comp_tv_template[]`, `lzorle_decomp_tv_template[]`, `lz4_comp_tv_template[]`, `lz4_decomp_tv_template[]`, `lz4hc_comp_tv_template[]`, `lz4hc_decomp_tv_template[]`, `zstd_comp_tv_template[]`, and `zstd_decomp_tv_template[]` from lines 34233-35642. They provide paired compress/decompress fixtures for known plaintexts and expected compressed streams.
- `crc32_tv_template[]` and `crc32c_tv_template[]` at lines 34469-35342 are `struct hash_testvec` arrays. They cover empty inputs, the ASCII string `abcdefg`, keyed/seeded empty inputs, several 40-byte blocks, a 240-byte aggregate block, and 2048-byte long-message inputs. Expected digests are 4-byte raw outputs.
- `xxhash64_tv_template[]` at lines 35344-35448 is a `struct hash_testvec` table with unkeyed and keyed 64-bit xxhash cases. It covers empty, 1-byte, 14-byte, and 222-byte messages, and uses an 8-byte seed/key for keyed cases.
- `essiv_aes_cbc_tv_template[]` at lines 35645-35854 is a `struct cipher_testvec` array for ESSIV-wrapped AES-CBC. It reuses AES-CBC-like plaintext/key sizes but expects ESSIV-derived IV behavior. Cases include 16-, 24-, and 32-byte AES keys and message lengths from one block up to 496 bytes.
- `essiv_hmac_sha256_aes_cbc_tv_temp[]` at lines 35857-36138 is a `struct aead_testvec` table for authenc-style ESSIV HMAC-SHA256 plus AES-CBC. It embeds an endian-dependent rtnetlink attribute header inside `.key`, then appends HMAC and encryption keys. Vectors exercise `.assoc` lengths of 16 and 24 bytes, plaintext lengths from 16 to 80 bytes, AES key lengths of 16/24/32 bytes, and ciphertext lengths equal to plaintext plus a 32-byte HMAC tag.
- `blake2_ordered_sequence` at lines 36140-36172 is a reusable 256-byte ascending sequence. The BLAKE2b tables from lines 36174-36445 use it as plaintext and/or key for digest sizes 160, 256, 384, and 512 bits.
- `aes_xctr_tv_template[]` at lines 36450-37138 is a `struct cipher_testvec` table for AES-XCTR. It uses 16-byte IVs, AES-128/192/256 keys, and message lengths chosen around block-size boundaries and larger sizes: 1, 15, 16, 17, 31, 48, 128, 255, and 512 bytes.
- `aes_hctr2_tv_template[]` at lines 37143-37810 is a `struct cipher_testvec` table for AES-HCTR2. It uses 32-byte IV/tweak material, AES-128/192/256 keys, and lengths from 16 through 512 bytes, including non-block-aligned 31/255-byte cases. The comment states these were generated using Google's HCTR2 project.
- `AUTHENC_KEY_HEADER(enckeylen)` at lines 37812-37820 abstracts the endian-dependent authenc key header. On little-endian builds it emits `08 00 01 00`, while big-endian builds emit `00 08 00 01`; both concatenate the provided encryption-key length field.
- Kerberos AEAD tables at lines 37822-38161 are `struct aead_testvec` arrays:
  - `krb5_test_aes128_cts_hmac_sha256_128[]` uses RFC8009 AES-128 CTS plus HMAC-SHA256-128 material, with 16-byte integrity key and 16-byte encryption key.
  - `krb5_test_aes256_cts_hmac_sha384_192[]` uses RFC8009 AES-256 CTS plus HMAC-SHA384-192 material, with 32-byte integrity key and 24-byte encryption key material as encoded in the fixture.
  - `krb5_test_camellia_cts_cmac[]` uses RFC6803 Camellia CTS-CMAC vectors for 128- and 256-bit cases.

## Control Flow

There is no direct branching or function execution in this chunk except preprocessor selection. Runtime test control is implied: `testmgr.c` or adjacent registry tables select these arrays by algorithm name, then iterate each vector and call the hash, cipher, compression, or AEAD test runner according to the associated struct type and vector count.

The only local compile-time control flow is endian selection:

- `essiv_hmac_sha256_aes_cbc_tv_temp[]` embeds `#ifdef __LITTLE_ENDIAN` inside each authenc key literal at lines 35859-36100.
- `AUTHENC_KEY_HEADER(enckeylen)` centralizes the same endian split at lines 37812-37820 for Kerberos AEAD vectors.

## State And Invariants

- All fixtures are `static const`, so they contribute read-only test data and no mutable runtime state.
- Length fields are authoritative. Many byte strings contain `\x00`, and some inputs are longer or shorter than natural C string lengths. Correct consumers must use `.len`, `.psize`, `.ksize`, `.plen`, `.clen`, `.alen`, `.inlen`, and `.outlen`.
- Compression inputs and outputs are bounded by `COMP_BUF_SIZE == 512`; all visible compression examples fit that buffer.
- Cipher vectors assume `.len` applies to both plaintext and ciphertext. AEAD vectors use `.clen` for ciphertext plus tag, commonly `plen + tag_len`.
- BLAKE2b vectors use compound literals `(u8[]){ ... }` for `.digest`, requiring C99 compound literal support in the kernel build mode and a visible `u8` typedef from kernel headers.
- The chunk ends with `#endif /* _CRYPTO_TESTMGR_H */` at line 38163, closing the include guard that was opened earlier in the file.

## Dependencies

- Struct definitions for `hash_testvec`, `cipher_testvec`, and `aead_testvec` are declared earlier in `testmgr.h`, outside this chunk.
- The test arrays depend on kernel integer typedefs such as `u8`, endian macros such as `__LITTLE_ENDIAN`, and the crypto test manager's consumers that map algorithm names to these static arrays.
- External algorithm implementations under the Linux crypto API must interpret the algorithm-specific encodings: CTS, ESSIV, authenc, CRC32/CRC32C, xxhash64, BLAKE2b, AES-XCTR, AES-HCTR2, Kerberos CTS-HMAC, and Camellia CTS-CMAC.
- Compression vectors depend on test manager support for DEFLATE, LZO, LZO-RLE, LZ4, LZ4HC, and Zstandard formats and their expected parameterization. The DEFLATE comment fixes parameters to `winbits=-11`, `Z_DEFAULT_COMPRESSION`, and `MAX_MEM_LEVEL`.

## Risks And Edge Cases

- The first visible lines, 33820-34116, are only the tail of a prior cipher vector, apparently a 4096-byte case from `adiantum_xchacha20_aes_tv_template[]`; the table start and semantic label are outside this chunk. A merged report must not treat this as a standalone declaration.
- Endian-sensitive authenc headers are easy to corrupt. A byte-order mismatch in the inline headers or in `AUTHENC_KEY_HEADER()` would make otherwise correct cryptographic outputs fail during setkey parsing.
- Several vectors intentionally test non-block-aligned sizes around 15/16/17, 31/32, and 255/256 boundaries. Implementations that only handle full blocks or that mishandle CTS/tweak modes may pass normal block cases but fail these.
- Long CRC and cipher vectors have large string literals with embedded NUL bytes; editing or reformatting them risks length mismatches that the compiler will not necessarily catch.
- `struct comp_testvec` uses fixed arrays, not pointers. Adding larger compression fixtures would silently require increasing `COMP_BUF_SIZE` or changing the struct contract.
- Some Kerberos AEAD Camellia vectors omit `.assoc`/`.alen`, unlike the AES Kerberos vectors that set a 16-byte IV as associated data. Consumers need to understand whether NULL associated data is intentional for those algorithms.
- The BLAKE2b digest pointers use temporary-looking compound literal syntax, but because the literals occur at file scope they have static storage duration. Moving them into block scope would change lifetime semantics.

## Unresolved Cross-Chunk References

- The declaration that begins before line 33820 must be resolved in the previous chunk to identify the full vector table, its array name, and the earlier key/IV/plaintext context.
- The mapping from these array names to algorithm descriptors and vector counts is outside this chunk, likely in `testmgr.c` or earlier/later generated registry data. This chunk alone does not show which algorithms reference each table.
- Definitions and comments for `struct hash_testvec`, `struct cipher_testvec`, and `struct aead_testvec` are outside the requested line range; this report infers field meaning from their names and visible use.
- The final `#endif` closes a guard opened before this chunk, so whole-file preprocessing correctness depends on earlier chunks.
