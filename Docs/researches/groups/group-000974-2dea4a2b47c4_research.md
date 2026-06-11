## `sources/bpf-next/crypto/shash.c`
- Purpose: core frontend for synchronous hash (`shash`) transforms; handles keying, init/update/final/digest flow, state import/export, cloning, allocation, registration, and instance registration for the kernel crypto API.
- Important symbols/config: `crypto_shash_setkey()`, `crypto_shash_init()`, `crypto_shash_finup()`, `crypto_shash_digest()`, `{export,import}{,_core}()`, `crypto_clone_shash()`, `hash_prepare_alg()`, `shash_prepare_alg()`, and `crypto_shash_type`; flag-sensitive paths use `CRYPTO_TFM_NEED_KEY`, `CRYPTO_AHASH_ALG_BLOCK_ONLY`, `CRYPTO_AHASH_ALG_FINAL_NONZERO`, and `CRYPTO_AHASH_ALG_FINUP_MAX`.
- Dependencies/integration: depends on internal hash definitions from `"hash.h"` plus crypto core registration/spawn helpers, proc/netlink reporting, and scatterwalk-style state layout conventions; block-only algorithms get extra `descsize`/`statesize` storage (`blocksize + 1`) for tail buffering and saved partial length.
- Risks/study notes: block-only `finup` buffering/import/export is the trickiest logic here, especially the tail-length byte and overflow check in `crypto_shash_import()`; defaults intentionally return `-ENOSYS` for unsupported `setkey`/`export_core`/`import_core`; `hash_prepare_alg()` rejects nonzero `cra_alignmask`, so hash implementations cannot rely on generic alignmask handling here.

## `sources/bpf-next/crypto/sig.c`
- Purpose: defines the `sig` crypto type for public-key signature algorithms, including transform init/exit, allocation, registration, spawn grabbing, and template instance registration.
- Important symbols/config: `crypto_sig_type`, `crypto_alloc_sig()`, `crypto_register_sig()`, `sig_register_instance()`, `crypto_grab_sig()`, and `sig_prepare_alg()`; default ops `sig_default_sign()`, `sig_default_verify()`, and `sig_default_set_key()` return `-ENOSYS`, while `sig_default_size()` derives byte size from `key_size`.
- Dependencies/integration: built on `<crypto/internal/sig.h>` and crypto core algorithm/type infrastructure; procfs/netlink hooks only report the type string `"sig"`, so most behavior is delegated to per-algorithm callbacks.
- Risks/study notes: `set_pub_key` and `key_size` are mandatory, while `sign`, `verify`, `set_priv_key`, `max_size`, and `digest_size` may default; this means incomplete algorithms can register yet fail at runtime with `-ENOSYS`, so review callers for capability assumptions.

## `sources/bpf-next/crypto/simd.c`
- Purpose: shared helper for wrapping internal SIMD-capable AEAD implementations with an async compatibility layer that falls back to `cryptd` when SIMD cannot be used safely.
- Important symbols/config: `simd_aead_alg`, `simd_aead_ctx`, wrapper ops `{setkey,setauthsize,encrypt,decrypt}`, lifecycle hooks `{simd_aead_init,simd_aead_exit}`, and public helpers `simd_register_aeads_compat()` / `simd_unregister_aeads()`; wrappers are always registered with `CRYPTO_ALG_ASYNC`.
- Dependencies/integration: depends on `cryptd`, AEAD internals, and `crypto_simd_usable()`/`in_atomic()`; compat registration expects internal algorithm names and driver names prefixed with `"__"`, then exposes wrapper names without that prefix.
- Risks/study notes: request handling copies the parent `aead_request` into a subrequest stored in request context, so reqsize calculation in `simd_aead_init()` is critical; registration is two-phase (internal algs first, wrappers second), and cleanup relies on `simd_unregister_aeads()` to unwind partial failure cleanly.

## `sources/bpf-next/crypto/skcipher.c`
- Purpose: core frontend for symmetric-key cipher (`skcipher`) algorithms plus the generic scatterlist walking machinery used by skcipher and AEAD data paths.
- Important symbols/config: walk engine `skcipher_walk_{virt,aead_encrypt,aead_decrypt,done}` with fast/copy/slow/diff modes; transform ops `crypto_skcipher_{setkey,encrypt,decrypt,export,import}`; type/registration helpers `crypto_skcipher_type`, `crypto_alloc_{skcipher,sync_skcipher}()`, `crypto_register_skcipher()`, and `skcipher_alloc_instance_simple()`.
- Dependencies/integration: uses scatterwalk, internal AEAD/cipher/skcipher APIs, and local helpers from `"skcipher.h"`; supports both native skcipher implementations and “lskcipher” backends, distinguished by `cra_type != &crypto_skcipher_type`.
- Risks/study notes: the walker’s `res` contract is subtle (`res > 0` means unprocessed bytes, negative means error), and misusing it can produce silent corruption or `-EINVAL`; key setup has special unaligned-buffer handling and `CRYPTO_TFM_NEED_KEY` state; sync allocation additionally rejects transforms whose request size exceeds `MAX_SYNC_SKCIPHER_REQSIZE`, protecting on-stack request users.

## `sources/bpf-next/crypto/skcipher.h`
- Purpose: local internal header that exposes skcipher support routines used across this crypto subtree.
- Important symbols/config: declarations for `crypto_lskcipher_encrypt_sg()`, `crypto_lskcipher_decrypt_sg()`, `crypto_init_lskcipher_ops_sg()`, and shared validator `skcipher_prepare_alg_common()`.
- Dependencies/integration: includes `<crypto/internal/skcipher.h>` plus local `"internal.h"`; it bridges generic skcipher frontend code with local lskcipher scatter-gather helpers.
- Risks/study notes: minimal logic here, but it marks an implementation boundary: files including this header can depend on local SG-backed lskcipher plumbing that is not part of the public crypto API.

## `sources/bpf-next/crypto/sm3.c`
- Purpose: registers a synchronous hash implementation for SM3 by wrapping lower-level library routines from `<crypto/sm3.h>`.
- Important symbols/config: `SM3_CTX()` desc-context accessor, ops `{crypto_sm3_init,update,final,digest,export_core,import_core}`, and `sm3_alg` with names `"sm3"` / `"sm3-lib"`, priority `300`, block size `SM3_BLOCK_SIZE`, and `descsize = sizeof(struct sm3_ctx)`.
- Dependencies/integration: depends on the generic shash frontend from `crypto/internal/hash.h`; module init/exit call `crypto_register_shash()` / `crypto_unregister_shash()`, and aliases expose both canonical and library-style names.
- Risks/study notes: export/import are raw `memcpy()` of `struct sm3_ctx`, so state layout must remain valid for in-kernel users; `digest()` bypasses incremental state and directly calls `sm3()`, making it a good reference path when comparing one-shot vs streaming behavior.

## `sources/bpf-next/crypto/sm4.c`
- Purpose: generic SM4 library implementation providing constants, key expansion, and single-block encrypt/decrypt primitive support for higher-level mode wrappers.
- Important symbols/config: exported tables `crypto_sm4_fk`, `crypto_sm4_ck`, `crypto_sm4_sbox`; internal substitution/linear transforms `sm4_{t_non_lin_sub,key_lin_sub,enc_lin_sub,key_sub,enc_sub,round}`; public `sm4_expandkey()` and `sm4_crypt_block()`.
- Dependencies/integration: uses `<crypto/sm4.h>` for `struct sm4_ctx` and constants, plus endian/unaligned helpers; this file is a reusable primitive library rather than a registered algorithm by itself.
- Risks/study notes: only exact `SM4_KEY_SIZE` keys are accepted; the code exports both round tables and block/key routines, so ABI consumers inside the kernel may rely on these symbols; review endianness carefully, since key/input/output words are loaded and stored in big-endian form.

## `sources/bpf-next/crypto/sm4_generic.c`
- Purpose: registers the generic block-cipher API implementation for SM4 using the primitives from `sm4.c`.
- Important symbols/config: `sm4_setkey()`, `sm4_encrypt()`, `sm4_decrypt()`, and `sm4_alg`; the algorithm is registered as `CRYPTO_ALG_TYPE_CIPHER` with names `"sm4"` / `"sm4-generic"`, priority `100`, block size `SM4_BLOCK_SIZE`, and `cra_ctxsize = sizeof(struct sm4_ctx)`.
- Dependencies/integration: consumes `sm4_expandkey()` and `sm4_crypt_block()` from the SM4 library; registration is via the older cipher API (`crypto_alg.cra_u.cipher`), not the skcipher frontend.
- Risks/study notes: because this is a bare block cipher, mode composition happens elsewhere (`ecb(sm4)`, `cbc(sm4)`, etc.); key validation is delegated entirely to `sm4_expandkey()`, so behavior is straightforward but intentionally minimal.

## `sources/bpf-next/crypto/streebog_generic.c`
- Purpose: generic implementation of the Streebog hash function, registering both 256-bit and 512-bit shash variants.
- Important symbols/config: large precomputed constants `C` and `Ax`, compression helpers `streebog_{xor,xlps,round,add512,g}`, block/final stages `streebog_stage2()` / `streebog_stage3()`, and shash ops `{streebog_init,update,finup}`; both algorithms set `CRYPTO_AHASH_ALG_BLOCK_ONLY`.
- Dependencies/integration: depends on `crypto/internal/hash.h` and `crypto/streebog.h`; by using `BLOCK_ONLY`, it relies on `shash.c`’s generic partial-block buffering rather than implementing arbitrary-length `update()` internally.
- Risks/study notes: `streebog_update()` returns the leftover byte count instead of finalizing it, which is correct only in conjunction with the block-only shash wrapper; `streebog_stage3()` performs final padding, length accumulation, Sigma accumulation, and the two final `g()` invocations, so it is the main correctness hotspot.

## `sources/bpf-next/crypto/tcrypt.c`
- Purpose: kernel module for ad hoc crypto self-tests and speed benchmarks across hash, AEAD, and skcipher algorithms, including async and multibuffer paths.
- Important symbols/config: module params `alg`, `type`, `mask`, `mode`, `sec`, `num_mb`, `klen`; buffer helpers `testmgr_alloc_buf()` / `testmgr_free_buf()`; large families of benchmark drivers like `test_{aead,ahash,hash,skcipher,acipher,mb_*}_speed()`; `do_test()` maps numeric `mode` values to algorithm tests/benchmarks; module init runs via `late_initcall`.
- Dependencies/integration: uses the public crypto API, `crypto_wait` callbacks, page-backed scratch buffers, and templates from `"tcrypt.h"`; it is intentionally init-time only and usually returns `-EAGAIN` after finishing so the module does not stay loaded.
- Risks/study notes: control flow is intentionally sprawling and table-free, so mode maintenance is manual and error-prone; benchmarking is coarse (jiffies or `get_cycles()`), not rigorous profiling; `tcrypt_test()` special-cases FIPS-mode `-EINVAL`/`-ECANCELED`, and `num_mb` is forced to at least 1 before dispatch.

## `sources/bpf-next/crypto/tcrypt.h`
- Purpose: local data header for `tcrypt.c`, defining benchmark templates and static test vectors.
- Important symbols/config: template structs `cipher_speed_template`, `aead_speed_template`, `hash_speed`; DES3 vector `des3_speed_template`; null-terminated key-size arrays such as `speed_template_16_24_32` and `aead_speed_template_20_28_36`; `generic_hash_speed_template` enumerates `(blen, plen)` combinations.
- Dependencies/integration: consumed directly by `tcrypt.c` to drive mode-specific benchmark loops; the zero terminators are part of the control protocol for iterating key-size arrays.
- Risks/study notes: definitions are `static` in a header, so each translation unit would get its own copy if included elsewhere; the file is effectively configuration data, and understanding it helps decode the large `do_test()` switch without chasing numeric literals.

## `sources/bpf-next/crypto/tea.c`
- Purpose: registers three legacy block ciphers: TEA, XTEA, and XETA (the compatibility variant for historically misordered XTEA implementations).
- Important symbols/config: constants for key/block sizes, rounds, and delta; context structs `tea_ctx` / `xtea_ctx`; per-variant `{setkey,encrypt,decrypt}` routines; `tea_algs[3]` registers `"tea"`, `"xtea"`, and `"xeta"` as `CRYPTO_ALG_TYPE_CIPHER`.
- Dependencies/integration: uses the older cipher API with direct block callbacks and unaligned little-endian loads/stores; registration/unregistration is batched with `crypto_register_algs()` / `crypto_unregister_algs()`.
- Risks/study notes: `tea_setkey()` and `xtea_setkey()` ignore `key_len` and always read 16 bytes, relying on crypto-core keysize enforcement rather than local validation; `xtea_decrypt()`/`xeta_decrypt()` cast the context as `struct tea_ctx *`, which works only because the layouts match exactly; XETA exists solely for compatibility with incorrect XTEA implementations, so do not treat it as a standards-correct cipher.
