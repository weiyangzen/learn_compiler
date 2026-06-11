## `sources/bpf-next/lib/crypto/blake2s.c`
- Purpose: generic library implementation of BLAKE2s hashing/PRF compression, update, and finalization for kernel crypto users.
- Important symbols/config: `blake2s_sigma` permutation table, `blake2s_increment_counter()`, `blake2s_compress_generic()`, `blake2s_update()`, `blake2s_final()`, `blake2s_set_lastblock()`. `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH` switches `blake2s_compress` to an arch header implementation.
- Dependencies/integration: uses `struct blake2s_ctx` and constants from `<crypto/blake2s.h>`, endian helpers, `unrolled_full`, and exports `blake2s_update`/`blake2s_final` for other kernel code.
- Risks/study notes: `blake2s_update()` intentionally leaves the last block buffered, so block counting/final `inc` behavior matters; finalization zero-pads and passes `ctx->buflen` as the increment for the last block. Debug assertions catch misuse, and `memzero_explicit()` clears sensitive state.

## `sources/bpf-next/lib/crypto/chacha-block-generic.c`
- Purpose: generic ChaCha core block functions, producing either a normal ChaCha keystream block or the HChaCha subkey block.
- Important symbols/config: `chacha_permute()` performs 20- or 12-round quarter-round schedule; `chacha_block_generic()` adds original state and increments `state->x[12]`; `hchacha_block_generic()` omits feed-forward and extracts words for XChaCha.
- Dependencies/integration: relies on `struct chacha_state`, `CHACHA_BLOCK_SIZE`, `HCHACHA_OUT_WORDS`, `rol32()`, `put_unaligned_le32()`, and `chacha_zeroize_state()` from `<crypto/chacha.h>`.
- Risks/study notes: only round counts 20 and 12 are accepted via `WARN_ON_ONCE`; counter increment is 32-bit at `x[12]` only, so callers must own nonce/counter layout and overflow policy.

## `sources/bpf-next/lib/crypto/chacha.c`
- Purpose: thin dispatch layer for ChaCha stream encryption and HChaCha block derivation, selecting generic or arch-specialized code.
- Important symbols/config: `chacha_crypt_generic()` loops blockwise with a stack `stream` buffer; `CONFIG_CRYPTO_LIB_CHACHA_ARCH` can override via included `chacha.h`; exported entry points are `chacha_crypt()` and `hchacha_block()`.
- Dependencies/integration: depends on `chacha_block_generic()`, `hchacha_block_generic()`, and `crypto_xor_cpy()`. Module init hooks are optional via `chacha_mod_init_arch`.
- Risks/study notes: this file owns almost no algorithmic policy; correctness depends on state initialization elsewhere and on arch overrides matching generic semantics.

## `sources/bpf-next/lib/crypto/chacha20poly1305.c`
- Purpose: software implementation of ChaCha20-Poly1305 and XChaCha20-Poly1305 AEAD, including linear-buffer and scatterlist in-place paths.
- Important symbols/config: `chacha_load_key()`, `xchacha_init()`, `__chacha20poly1305_encrypt()`, `__chacha20poly1305_decrypt()`, and `chacha20poly1305_crypt_sg_inplace()`. Uses `POLY1305_KEY_SIZE`, `POLY1305_DIGEST_SIZE`, `XCHACHA20POLY1305_NONCE_SIZE`.
- Dependencies/integration: composes `chacha20_crypt()`, `hchacha_block()`, Poly1305 init/update/final, `crypto_memneq()`, `ZERO_PAGE(0)` padding, and scatterlist iterators. Exports encrypt/decrypt APIs for both contiguous and SG callers.
- Risks/study notes: decrypt authenticates before decrypting the payload in the contiguous path; SG path has tricky logic around partial blocks and MAC storage across SG boundaries. Sensitive buffers and key material are explicitly zeroed.

## `sources/bpf-next/lib/crypto/curve25519-fiat32.c`
- Purpose: 32-bit-optimized, fiat-crypto-derived Curve25519 scalar multiplication backend.
- Important symbols/config: field types `fe` and `fe_loose`; byte conversion `fe_frombytes()`/`fe_tobytes()`; arithmetic helpers `fe_add`, `fe_sub`, `fe_mul_*`, `fe_sq_*`, `fe_invert()`, `fe_cswap()`, `fe_mul121666()`; public entry `curve25519_generic()`.
- Dependencies/integration: uses `<crypto/curve25519.h>` for key size and secret clamping, `get_unaligned_le32()`, and `memzero_explicit()`. This is one candidate backend behind the higher-level `curve25519()` wrapper.
- Risks/study notes: generated arithmetic is dense and hard to audit line-by-line, but comments document limb bounds and proof lineage. The Montgomery ladder is constant-time via `fe_cswap()`, and many temporaries are scrubbed at exit.

## `sources/bpf-next/lib/crypto/curve25519-hacl64.c`
- Purpose: 64-bit/`u128`-optimized HACL*-derived Curve25519 scalar multiplication backend.
- Important symbols/config: low-level mask helpers `u64_eq_mask()`/`u64_gte_mask()`, field ops `fmul_fmul()`, `fsquare_fsquare_()`, `crecip()`, ladder helpers `point_swap_conditional()`, `addanddouble_fmonty()`, `ladder_cmult()`, formatting helpers `format_fexpand()`/`format_fcontract()`, public entry `curve25519_generic()`.
- Dependencies/integration: depends on `u128` support, `<crypto/curve25519.h>`, unaligned loads/stores, and explicit secret clamping. It is the alternative generic backend selected by build/compiler capabilities.
- Risks/study notes: code is more structured than the fiat32 variant but still machine-generated style. Constant-time behavior relies on mask-based swaps and fixed-operation ladders; correctness hinges on canonical field packing/unpacking and carry routines.

## `sources/bpf-next/lib/crypto/curve25519.c`
- Purpose: public Curve25519 wrapper that selects arch or generic backend and exposes shared-key/public-key generation APIs.
- Important symbols/config: `curve25519_null_point`, `curve25519_base_point`, `curve25519_arch()`, `curve25519_base_arch()`, exported `curve25519()` and `curve25519_generate_public()`. `CONFIG_CRYPTO_LIB_CURVE25519_ARCH` can replace the default backend.
- Dependencies/integration: delegates to `curve25519_generic()` from one backend file or arch-specific code, and uses `crypto_memneq()` to reject null outputs and null secrets.
- Risks/study notes: API returns `bool` rather than the shared secret itself as validity signal; null-point rejection is important because X25519 can legally map malicious inputs to all-zero output.

## `sources/bpf-next/lib/crypto/des.c`
- Purpose: table-driven DES and 3DES EDE implementation with key expansion and block encrypt/decrypt routines.
- Important symbols/config: large static tables `pc1`, `rs`, `pc2`, S-boxes `S1`-`S8`; macros `IP`, `FP`, `ROUND`, `DES_PC2`; functions `des_ekey()`, `dkey()`, `des_encrypt()`, `des_decrypt()`, `des3_ede_expand_key()`, `des3_ede_encrypt()`, `des3_ede_decrypt()`.
- Dependencies/integration: uses crypto DES context types from `<crypto/des.h>` and internal verification helpers from `<crypto/internal/des.h>`. Exported for kernel crypto consumers.
- Risks/study notes: `des_expand_key()` rejects weak keys with `-ENOKEY`, while the decryption-key path used inside 3DES skips weak-key checking itself. This is classic table-heavy code, so side-channel properties are weaker than modern constant-time primitives.

## `sources/bpf-next/lib/crypto/fips-mldsa.h`
- Purpose: embedded ML-DSA-65 FIPS self-test vectors: signature, public key, and message.
- Important symbols/config: `fips_test_mldsa65_signature`, `fips_test_mldsa65_public_key`, `fips_test_mldsa65_message`, all `__initconst __maybe_unused`.
- Dependencies/integration: included by `mldsa.c` when `CONFIG_CRYPTO_FIPS` self-test is enabled.
- Risks/study notes: pure data header; maintenance risk is vector drift if algorithm encoding changes elsewhere.

## `sources/bpf-next/lib/crypto/fips.h`
- Purpose: generated FIPS test-vector header for generic crypto self-tests.
- Important symbols/config: fixed `fips_test_data`, `fips_test_key`, and expected digests/MACs for HMAC-SHA1/SHA256/SHA512, SHA3-256, and AES-CMAC.
- Dependencies/integration: consumers are not shown here, but the file is generated by `gen-fips-testvecs.py` per the header comment.
- Risks/study notes: data-only ABI for self-tests; regeneration process matters more than code behavior.

## `sources/bpf-next/lib/crypto/gf128hash.c`
- Purpose: library implementation of GHASH and POLYVAL over GF(2^128), with generic constant-time multiplication and optional arch overrides.
- Important symbols/config: `clmul64()` and fallback `clmul32()` emulate carryless multiplication; `polyval_mul_generic()`, `ghash_blocks_generic()`, `polyval_blocks_generic()`, key/accumulator conversion helpers, exported `ghash_*` and `polyval_*` APIs. `CONFIG_ARCH_SUPPORTS_INT128` and `CONFIG_CRYPTO_LIB_GF128HASH_ARCH` affect implementation choice.
- Dependencies/integration: uses `struct ghash_ctx`/`polyval_ctx`, endian helpers, unaligned access, optional arch header hooks, and `memzero_explicit()` on final.
- Risks/study notes: partial-block handling differs between GHASH and POLYVAL because byte order/layout differs; GHASH buffers bytes reversed into `acc.bytes`. The generic multiplication is designed to avoid table-based timing leakage.

## `sources/bpf-next/lib/crypto/gf128mul.c`
- Purpose: older GF(2^128) multiplication helpers, including `x^8` multiply and a 64 KiB precomputed-table multiplier.
- Important symbols/config: reduction tables `gf128mul_table_be`, macros `xda_be`/`xda_le`, `gf128mul_x8_ble()`, `gf128mul_lle()`, `gf128mul_init_64k_bbe()`, `gf128mul_64k_bbe()`, `gf128mul_free_64k()`.
- Dependencies/integration: uses `be128`/`le128` types and helpers from `<crypto/gf128mul.h>`, dynamic allocation via `kzalloc_obj()` and `kfree_sensitive()`.
- Risks/study notes: `gf128mul_lle()` includes explicit cacheline-alignment work to reduce timing leakage from conditional XOR selection, but the 64 KiB table approach is still memory-heavy and not the same design as newer `gf128hash.c`.

## `sources/bpf-next/lib/crypto/hash_info.c`
- Purpose: registry arrays mapping kernel `hash_algo` enum values to names and digest sizes.
- Important symbols/config: exported `hash_algo_name[]` and `hash_digest_size[]`.
- Dependencies/integration: depends on enum ordering and digest-size macros from `<crypto/hash_info.h>`.
- Risks/study notes: correctness is entirely index coupling with `HASH_ALGO_*`; additions require synchronized updates or callers will see null names or wrong sizes.

## `sources/bpf-next/lib/crypto/md5.c`
- Purpose: MD5 hash and HMAC-MD5 library implementation with optional arch block transform override.
- Important symbols/config: `md5_iv`, boolean functions `F1`-`F4`, `MD5STEP`, `md5_block_generic()`, `md5_update()`, `__md5_final()`, `md5_final()`, one-shot `md5()`, HMAC key prep/init/final helpers. `CONFIG_CRYPTO_LIB_MD5_ARCH` may replace `md5_blocks`.
- Dependencies/integration: uses `<crypto/md5.h>`, `<crypto/hmac.h>`, endian conversion helpers, `REPEAT_BYTE()`, and exports both hash and HMAC APIs.
- Risks/study notes: implementation is conventional Merkle-Damgard buffering. `__md5_final()` writes the length field via a cast to `__le64 *`, so alignment assumptions come from the internal buffer layout. MD5/HMAC-MD5 remain for compatibility, not modern security.

## `sources/bpf-next/lib/crypto/memneq.c`
- Purpose: constant-time memory inequality primitive used by crypto verification code.
- Important symbols/config: `__crypto_memneq_generic()`, special-case `__crypto_memneq_16()`, exported `__crypto_memneq()`. `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` selects wider loads.
- Dependencies/integration: public callers are expected to use the `crypto_memneq` wrapper from `<crypto/utils.h>`.
- Risks/study notes: returns nonzero-on-difference rather than boolean equality. `OPTIMIZER_HIDE_VAR()` is central to keeping compilers from collapsing the constant-time accumulation.

## `sources/bpf-next/lib/crypto/mips/chacha-core.S`
- Purpose: MIPS assembly implementation of `chacha_crypt_arch` and `hchacha_block_arch`.
- Important symbols/config: register aliases for state words `X0`-`X15`, macros `AXR`, `STORE_ALIGNED`, `STORE_UNALIGNED`, jump-table macros for tail handling, endianness macro `CPU_TO_LE32`. Handles alignment-sensitive XOR and block counter in `NONCE_0`.
- Dependencies/integration: wired into C dispatch via `mips/chacha.h`; expects `struct chacha_state` layout matching the generic C implementation.
- Risks/study notes: tail-byte handling and alignment jump tables are the easiest places for regressions. Counter increment happens in-register and is written back to `state[12]` on exit, so state persistence semantics must match C.

## `sources/bpf-next/lib/crypto/mips/chacha.h`
- Purpose: arch header declaring MIPS ChaCha/HChaCha assembly entry points.
- Important symbols/config: `asmlinkage void chacha_crypt_arch(...)` and `hchacha_block_arch(...)`.
- Dependencies/integration: included by `chacha.c` when the MIPS arch implementation is selected.
- Risks/study notes: interface contract is thin but strict; argument ordering and state layout must stay synchronized with the assembly.

## `sources/bpf-next/lib/crypto/mips/poly1305-mips.pl`
- Purpose: Perl generator that emits MIPS assembly for Poly1305 init/block/emit routines across multiple ABIs.
- Important symbols/config: `$flavour` controls `o32/n32/64/nubi32/nubi64`; emits either 64-bit or 32-bit code paths; handles endianness via `MIPSEB`; exports generated `poly1305_init`, `poly1305_blocks`, `poly1305_emit`.
- Dependencies/integration: intended to generate assembly consumed with `mips/poly1305.h`; contains ABI-specific register conventions and uses MIPS multiply variants depending on ISA level.
- Risks/study notes: this is source-of-truth codegen, not runtime logic. Any manual patch must respect both Perl templating and produced assembly semantics. Kernel symbol renaming to `poly1305_block_init` under `__KERNEL__` is easy to miss.

## `sources/bpf-next/lib/crypto/mips/poly1305.h`
- Purpose: declarations for MIPS Poly1305 accelerated routines.
- Important symbols/config: `poly1305_block_init()`, `poly1305_blocks()`, `poly1305_emit()`.
- Dependencies/integration: meant to match assembly emitted by `poly1305-mips.pl` and the Poly1305 state structs from surrounding crypto headers.
- Risks/study notes: the `hibit`/`len` calling convention is part of the ABI surface for the arch backend.

## `sources/bpf-next/lib/crypto/mips/sha1.h`
- Purpose: MIPS Octeon-specific SHA-1 block compression override.
- Important symbols/config: `octeon_sha1_store_hash()`, `octeon_sha1_read_hash()`, `sha1_blocks()`. Uses Octeon COP2 hash/block registers.
- Dependencies/integration: selected instead of `sha1_blocks_generic()` when Octeon crypto hardware is available; depends on `<asm/octeon/crypto.h>` and `<asm/octeon/octeon.h>`.
- Risks/study notes: falls back directly to generic code when hardware is absent. State marshalling packs 5 SHA-1 words into 64-bit hardware slots, with a temporary union for the tail word.

## `sources/bpf-next/lib/crypto/mips/sha256.h`
- Purpose: MIPS Octeon-specific SHA-256 block compression override.
- Important symbols/config: single `sha256_blocks()` wrapper that writes four 64-bit state words and eight 64-bit block words to hardware.
- Dependencies/integration: depends on Octeon crypto enable/disable helpers and `sha256_blocks_generic()` fallback.
- Risks/study notes: assumes the SHA-256 state struct is naturally representable as four 64-bit chunks; any layout change would break this header.

## `sources/bpf-next/lib/crypto/mips/sha512.h`
- Purpose: MIPS Octeon-specific SHA-512/SHA-384 block compression override.
- Important symbols/config: `sha512_blocks()` streams eight hash words and sixteen block words through Octeon SHA-512 hardware helpers.
- Dependencies/integration: same Octeon hardware framework as SHA-1/SHA-256, with generic fallback.
- Risks/study notes: straightforward wrapper, but tightly coupled to block/state layout and Octeon helper semantics.

## `sources/bpf-next/lib/crypto/mldsa.c`
- Purpose: ML-DSA signature verification implementation plus optional FIPS self-test.
- Important symbols/config: parameter table `mldsa_parameter_sets`, NTT constants `zetas_times_2_32`, arithmetic core `Zq_mult()`, `ntt()`, `invntt_and_mul_2_32()`, decoding helpers `decode_t1_elem()`, `decode_z()`, `decode_hint_vector()`, sampling `sample_in_ball()`, matrix expansion `rej_ntt_poly()`, `use_hint()`, `encode_w1()`, and exported `mldsa_verify()`.
- Dependencies/integration: uses SHAKE/SHA3, `crypto/mldsa.h`, `fips-mldsa.h`, slab allocation, and explicit workspace sizing keyed by parameter set. Verification reconstructs `c`, `mu`, `w'_1`, and compares `ctildeprime`.
- Risks/study notes: this is verify-only, not signing. The code deliberately trades memory for on-demand generation of matrix rows and decoded `t1`. Bounds and Montgomery-domain comments are essential for understanding correctness. Final compare uses plain `memcmp()`, which is fine for public verification results. FIPS self-test runs only for ML-DSA-65 and panics on failure.

## `sources/bpf-next/lib/crypto/mpi/Makefile`
- Purpose: build manifest for the kernel MPI multiprecision library.
- Important symbols/config: `obj-$(CONFIG_MPILIB) = mpi.o`; `mpi-y` enumerates generic limb helpers and higher-level MPI operations.
- Dependencies/integration: Kbuild aggregates the listed objects into `mpi.o` when `CONFIG_MPILIB` is enabled.
- Risks/study notes: object ordering can matter for duplicate symbol resolution only if multiple implementations exist elsewhere; here it mainly documents library composition.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-add1.c`
- Purpose: limb-wise addition helper for equal-sized MPI arrays.
- Important symbols/config: `mpihelp_add_n()` adds `s1_ptr` and `s2_ptr` into `res_ptr`, returning final carry.
- Dependencies/integration: uses `mpi_ptr_t`, `mpi_size_t`, `mpi_limb_t` from `mpi-internal.h`.
- Risks/study notes: negative-index loop style is classic GMP-derived optimization and can look surprising. Overlap assumptions are implicit in low-level callers.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-lshift.c`
- Purpose: left-shift helper for MPI limb arrays by a nonzero bit count smaller than one limb.
- Important symbols/config: `mpihelp_lshift()` shifts `usize` limbs, returns bits shifted out of the high end.
- Dependencies/integration: relies on `BITS_PER_MPI_LIMB` and MPI internal types.
- Risks/study notes: contract requires `wp >= up` for in-place use because the loop writes from high to low. The code increments `wp` before writing, so pointer arithmetic deserves attention when auditing.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul1.c`
- Purpose: multiply an MPI array by a single limb.
- Important symbols/config: `mpihelp_mul_1()` uses `umul_ppmm()` to produce low/high halves and returns the carry limb.
- Dependencies/integration: depends on `longlong.h` for portable wide multiplication macros.
- Risks/study notes: another negative-index loop. Callers must provision one extra result limb for the returned carry.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul2.c`
- Purpose: fused multiply-add helper for one-limb times multi-limb accumulation.
- Important symbols/config: `mpihelp_addmul_1()` computes `res += s1 * s2_limb`, returning carry.
- Dependencies/integration: same MPI/`longlong.h` infrastructure as other helpers.
- Risks/study notes: carry propagation combines product carry and accumulation carry; this routine is a core building block for schoolbook multiplication.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-mul3.c`
- Purpose: fused multiply-subtract helper for one-limb times multi-limb accumulation.
- Important symbols/config: `mpihelp_submul_1()` computes `res -= s1 * s2_limb`, returning borrow/carry.
- Dependencies/integration: parallel to `mpihelp_addmul_1()`, used in division/reduction style code.
- Risks/study notes: subtraction overflow is tracked with `prod_low > x`; callers need to interpret the returned limb as borrow propagation.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-rshift.c`
- Purpose: right-shift helper for MPI limb arrays by a sub-limb bit count.
- Important symbols/config: `mpihelp_rshift()` returns bits shifted out of the low end.
- Dependencies/integration: uses MPI internal limb sizing macros.
- Risks/study notes: in-place contract is opposite of lshift: `wp <= up`. The function pre-decrements `wp`, which is easy to misread during maintenance.

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-sub1.c`
- Purpose: limb-wise subtraction helper for equal-sized MPI arrays.
- Important symbols/config: `mpihelp_sub_n()` subtracts `s2_ptr` from `s1_ptr` into `res_ptr`, returning final borrow.
- Dependencies/integration: same GMP-style MPI helper layer as the other files.
- Risks/study notes: borrow is accumulated by first adding prior carry to the subtrahend, then checking `y > x` after the main subtract. Negative-index looping again is intentional performance style.
