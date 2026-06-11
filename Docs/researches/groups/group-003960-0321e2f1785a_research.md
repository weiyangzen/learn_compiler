## `sources/bpf-next/lib/crypto/arm/sha1-armv7-neon.S`
- Purpose: hand-written ARMv7/NEON SHA-1 block transform, exported as `sha1_transform_neon(state, data, nblocks)`.
- Important symbols: `_R_F1.._R_F4` implement the four SHA-1 round functions; `W_PRECALC_00_15`, `WPRECALC_16_31_*`, and `WPRECALC_32_79_*` build the message schedule in NEON registers and spill `W[i] + K` words to the stack; `.LK_VEC` holds duplicated round constants.
- Dependencies/config: uses `ENTRY/ENDPROC` from `<linux/linkage.h>`, assembler helpers from `<asm/assembler.h>`, and `CONFIG_CPU_BIG_ENDIAN` via `ARM_LE(...)` to byte-swap input only on little-endian builds.
- Integration role: this is the arm32 fast path selected by `sha1.h` when kernel-mode SIMD is usable; it updates the in-memory chaining state directly.
- Risks: very macro-dense and pipeline-coupled; stack layout and round/message-schedule interleaving are fragile. The loop preloads the next block during rounds 64-79, so off-by-one or block-count bugs would be hard to debug. Endianness handling is implicit in `ARM_LE`.
- Study notes: read it as three phases: preload first 16 words, rounds 0-63 with rolling schedule generation, then rounds 64-79 plus either next-block preload or finalization.

## `sources/bpf-next/lib/crypto/arm/sha1-ce-core.S`
- Purpose: SHA-1 transform using ARMv8 Crypto Extensions on 32-bit ARM, exported as `sha1_ce_transform`.
- Important symbols: `add_only` and `add_update` macros wrap `sha1h`, `sha1c`, `sha1p`, `sha1m`, `sha1su0`, and `sha1su1`; `.Lsha1_rcon` stores vectorized round constants.
- Dependencies/config: requires `.arch armv8-a` and `.fpu crypto-neon-fp-armv8`; byte-swaps inputs when `CONFIG_CPU_BIG_ENDIAN` is not set.
- Integration role: higher-priority SHA-1 accelerator than the generic NEON path, selected when SHA1 crypto instructions are available.
- Risks: relies on alternating `ta0/ta1` and `dg1a*/dg1b*` register aliases to keep the schedule and state in flight; easy to misread if tracing rounds manually.
- Study notes: compared with the NEON-only SHA-1 code, this file is much shorter because ARMv8 SHA instructions collapse large parts of the round logic and message expansion.

## `sources/bpf-next/lib/crypto/arm/sha1.h`
- Purpose: arch dispatch layer for SHA-1 on arm32.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sha1_blocks()` chooses `sha1_ce_transform`, `sha1_transform_neon`, or `sha1_block_data_order`; `sha1_mod_init_arch()` probes `elf_hwcap`/`elf_hwcap2` for `HWCAP_NEON` and `HWCAP2_SHA1`.
- Dependencies: `<asm/simd.h>` for `may_use_simd()` and `scoped_ksimd()`.
- Integration role: central policy point that gates all accelerated SHA-1 use on both CPU capability and kernel SIMD safety.
- Risks: acceleration is completely disabled without `CONFIG_KERNEL_MODE_NEON`; correctness also depends on callers entering paths where SIMD is allowed.
- Study notes: the nested static-key check makes CE a sub-feature of NEON here; CE is only reached inside the NEON-capable branch.

## `sources/bpf-next/lib/crypto/arm/sha256-armv4.pl`
- Purpose: Perl code generator that emits multiple SHA-256 implementations for arm32: scalar ARMv4/ARMv7, NEON, and ARMv8-instruction-assisted paths.
- Important symbols: `BODY_00_15()` and `BODY_16_XX()` generate scalar round code; `Xupdate()`/`Xpreload()` synthesize NEON message schedule logic; `unsha256()` emits raw instruction encodings for `sha256h`, `sha256h2`, `sha256su0`, `sha256su1` when assemblers lack support.
- Dependencies/config: output adapts to `__KERNEL__`, `__ARM_ARCH__`, `__ARM_MAX_ARCH__`, endianness, Thumb2, and optional `OPENSSL_armcap_P`.
- Integration role: source-of-truth generator for a family of generated `.S` files; also embeds runtime dispatch in non-kernel builds.
- Risks: generated code is architecture- and assembler-version-sensitive; instruction encoding fallback is powerful but opaque. Kernel and OpenSSL/non-kernel behaviors diverge in several places.
- Study notes: separate the file mentally into three generators: scalar baseline, NEON path, and ARMv8 SHA extension path. The Perl is mostly structured assembly templating, not algorithmic Perl.

## `sources/bpf-next/lib/crypto/arm/sha256-ce.S`
- Purpose: SHA-224/256 transform using ARMv8 Crypto Extensions on arm32.
- Important symbols: `add_only`/`add_update` macros combine `sha256su0`, `sha256su1`, `sha256h`, and `sha256h2`; `.Lsha256_rcon` stores all 64 SHA-256 constants.
- Dependencies/config: requires ARMv8 crypto/NEON ISA; byte-swaps inputs on little-endian builds.
- Integration role: CE fast path called by `sha256.h` when `have_ce` is enabled.
- Risks: assumes the state layout matches `struct sha256_block_state` exactly and keeps all rounds entirely in vector registers, so ABI/register mistakes are catastrophic.
- Study notes: unlike SHA-1 CE, the constants are streamed from a table rather than built with immediates.

## `sources/bpf-next/lib/crypto/arm/sha256.h`
- Purpose: arm32 SHA-256 dispatcher.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sha256_blocks()` selects CE, NEON (`sha256_block_data_order_neon`), or scalar (`sha256_block_data_order`); `sha256_mod_init_arch()` checks `HWCAP_NEON` and `HWCAP2_SHA2`.
- Dependencies: `<asm/neon.h>`, `<asm/simd.h>`.
- Integration role: abstracts the implementation choice away from the generic SHA-256 core.
- Risks: same SIMD-availability caveat as SHA-1; CE is only reachable through the NEON-enabled branch.
- Study notes: function names reflect historical code origins: scalar and NEON paths use “block_data_order”, CE path uses “transform”.

## `sources/bpf-next/lib/crypto/arm/sha512-armv4.pl`
- Purpose: Perl generator for arm32 SHA-512 scalar and NEON implementations.
- Important symbols: `BODY_00_15()` emits the 64-bit scalar round in split hi/lo registers; `NEON_00_15()` and `NEON_16_79()` emit 64-bit NEON vectorized rounds; `WORD64` and `LO`/`HI` macros abstract endian word layout.
- Dependencies/config: adapts to `__KERNEL__`, `__ARM_ARCH__`, `__ARM_MAX_ARCH__`, `__ARMEL__`, and optional `OPENSSL_armcap_P`.
- Integration role: generated source provider for arm32 SHA-512 optimized backends.
- Risks: 64-bit arithmetic is manually decomposed across 32-bit registers in the scalar path, which is correctness-sensitive. Endian/layout handling is subtle and directly tied to caller expectations for state representation.
- Study notes: this file explicitly documents a historical ABI change: callers now store 64-bit state in native byte order, not an earlier mixed-dword convention.

## `sources/bpf-next/lib/crypto/arm/sha512.h`
- Purpose: arm32 SHA-512 dispatch wrapper.
- Important symbols/config: static key `have_neon`; `sha512_blocks()` selects NEON or scalar; `sha512_mod_init_arch()` uses `cpu_has_neon()`.
- Dependencies: `<asm/neon.h>`, `<asm/simd.h>`.
- Integration role: thin policy layer over the generated scalar and NEON transforms.
- Risks: no CE/SHA512-instruction path exists here, so performance depends entirely on NEON availability.
- Study notes: the `scoped_ksimd()` form is a single-statement block here, unlike the braced form used in other headers.

## `sources/bpf-next/lib/crypto/arm64/aes-ce-core.S`
- Purpose: low-level one-block AES helpers using ARMv8 AES instructions.
- Important symbols: `__aes_ce_encrypt`, `__aes_ce_decrypt`, `__aes_ce_sub`, and `__aes_ce_invert`.
- Dependencies/config: requires `.arch armv8-a+crypto`; consumes expanded round keys laid out as contiguous 16-byte round-key blocks.
- Integration role: these are the primitive block/key-schedule helpers used by `aes.h` and the higher-level mode wrappers.
- Risks: round-count handling is encoded by subtracting 2 then branching based on key size; this is compact but non-obvious. `__aes_ce_sub` uses `aese` on a zero block as an S-box primitive, so callers must understand that nonstandard use.
- Study notes: `__aes_ce_invert` is specifically for generating equivalent inverse-cipher round keys, not normal block decryption.

## `sources/bpf-next/lib/crypto/arm64/aes-ce.S`
- Purpose: ARM64 AES mode implementation using AES Crypto Extension instructions plus the shared mode wrapper include.
- Important symbols: `load_round_keys`, `round_Nx`, `do_block_Nx`, and the `encrypt_block*`/`decrypt_block*` macro families; `MAX_STRIDE` is set to 5 before including `aes-modes.S`.
- Dependencies/config: requires `.arch armv8-a+crypto`; depends on `aes-modes.S` for ECB/CBC/CTR/XTS/etc. entry points.
- Integration role: supplies the CE-backed implementation of the common AES mode API by defining the block-operation macros that `aes-modes.S` expects.
- Risks: all mode behavior here is indirect through macros; mistakes in register conventions propagate into many exported functions. The preload scheme assumes the round-key schedule format from `aes_expandkey_arm64()`.
- Study notes: read this file as a macro contract for `aes-modes.S`, not as standalone functions.

## `sources/bpf-next/lib/crypto/arm64/aes-cipher-core.S`
- Purpose: scalar table-based AES encrypt/decrypt core for ARM64 when AES instructions are unavailable.
- Important symbols: `__pair0/__pair1`, `__hround`, `fround`, `iround`, and `do_crypt`; exported as `__aes_arm64_encrypt` and `__aes_arm64_decrypt`.
- Dependencies/config: includes `<asm/cache.h>` and expects symbol tables such as `aes_enc_tab`, `aes_dec_tab`, and `crypto_aes_inv_sbox` to exist.
- Integration role: software fallback for single-block AES in `aes.h`.
- Risks: table lookups are data-dependent, so this is not instruction-constant like the CE path. Also tightly coupled to round-key and lookup-table layouts.
- Study notes: the macros carefully account for AArch64 indexed-load limitations from byte indices into 32-bit tables; that comment is central to understanding the load sequence.

## `sources/bpf-next/lib/crypto/arm64/aes-modes.S`
- Purpose: shared AES chaining-mode wrappers parameterized by either CE or NEON block primitives.
- Important symbols: exported mode entry points such as `aes_ecb_encrypt/decrypt`, `aes_cbc_*`, `aes_ctr_encrypt`, `aes_xctr_encrypt`, `aes_xts_*`, `aes_cbc_cts_*`, `aes_essiv_cbc_*`, and conditional `aes_mac_update`; `.Lcts_permute_table` supports CTS and tail handling.
- Dependencies/config: included by `aes-ce.S` and `aes-neon.S`; behavior depends on macros like `enc_prepare`, `decrypt_block4x`, `xts_load_mask`, and `MAX_STRIDE`.
- Integration role: common mode logic layer that reuses different block backends without duplicating mode code.
- Risks: tail handling in CTR/XCTR and CTS intentionally performs overlapping loads/stores and assumes temporary-buffer semantics for `<16` bytes. These assumptions must match higher-level callers exactly.
- Study notes: this file is where most user-visible AES behavior lives; the CE/NEON files mostly decide how a single block or a small batch is transformed.

## `sources/bpf-next/lib/crypto/arm64/aes-neon.S`
- Purpose: ARM64 NEON AES implementation without using AES crypto instructions.
- Important symbols: `prepare`, `sub_bytes`, `mix_columns`, and their 4x variants; `enc_prepare` and `dec_prepare` preload S-box tables and ShiftRows permutations; includes `aes-modes.S`.
- Dependencies/config: depends on external S-box symbols `crypto_aes_sbox` and `crypto_aes_inv_sbox`; uses PMULL for `mul_by_x2`; requires NEON but not AES instructions.
- Integration role: vectorized fallback backend for AES modes when ASIMD is available but AES instructions are not.
- Risks: table-based SubBytes in registers is less opaque than scalar tables but still more complex than hardware AES. XTS integration has a special branch for callers from the neon-bs driver.
- Study notes: unlike the CE version, this file implements the full AES round structure explicitly: AddRoundKey, ShiftRows, SubBytes, MixColumns.

## `sources/bpf-next/lib/crypto/arm64/aes.h`
- Purpose: arm64 AES integration layer: key expansion selection, single-block dispatch, CBC-MAC acceleration, exported mode symbols, and CPU feature init.
- Important symbols/config: static keys `have_neon` and `have_aes`; `aes_expandkey_arm64()` chooses generic or CE-assisted schedule generation; `aes_encrypt_arch()` / `aes_decrypt_arch()` dispatch block transforms; `aes_mod_init_arch()` enables static keys based on `ASIMD`/`AES`.
- Dependencies: `<asm/neon.h>`, `<asm/simd.h>`, `<linux/cpufeature.h>`, unaligned helpers, generic AES helpers, and the assembly entry points declared here.
- Integration role: the main bridge between generic lib/crypto AES code and arm64 assembly backends.
- Risks: key expansion uses SIMD availability at expansion time, not only at use time; callers must tolerate fallback-expanded keys being format-compatible. The temporary `ce_aes_expandkey()` export suggests migration in progress.
- Study notes: the decryption key generation comment explains why `__aes_ce_invert()` exists and how the key schedule is transformed for the equivalent inverse cipher.

## `sources/bpf-next/lib/crypto/arm64/chacha-neon-core.S`
- Purpose: NEON helpers for ChaCha and HChaCha on arm64, including 1-block and 4-block XOR paths.
- Important symbols: local `chacha_permute`, exported `chacha_block_xor_neon`, `hchacha_block_neon`, and `chacha_4block_xor_neon`; `.Lpermute`, `CTRINC`, and `ROT8` support rotations and masked tail stores.
- Dependencies/config: uses NEON/AArch64 integer instructions only; no feature probing here.
- Integration role: acceleration backend used by `chacha.h` when ASIMD is available.
- Risks: `chacha_4block_xor_neon` has complex mixed scalar/vector processing and overlapping tail stores for partial output. Correctness depends on the byte-count and counter update contract from the wrapper.
- Study notes: the 4-block function also computes a fifth block scalarly so that tails up to 5 blocks can be handled efficiently.

## `sources/bpf-next/lib/crypto/arm64/chacha.h`
- Purpose: arm64 ChaCha/HChaCha dispatch wrapper.
- Important symbols/config: static key `have_neon`; `chacha_doneon()` batches up to 5 blocks at a time; `hchacha_block_arch()` and `chacha_crypt_arch()` choose generic vs NEON; `chacha_mod_init_arch()` enables ASIMD support.
- Dependencies: generic ChaCha/HChaCha routines, `crypto_simd_usable()`, and SIMD scope helpers.
- Integration role: policy layer that decides when the assembly helpers are safe and worthwhile.
- Risks: the one-block NEON path copies through a stack buffer for partial blocks, while larger paths assume the 4-block helper’s tail semantics. Counter increments rely on `DIV_ROUND_UP(l, CHACHA_BLOCK_SIZE)`.
- Study notes: NEON is only used for payloads larger than one block; short inputs stay generic to avoid setup cost and awkward tail handling.

## `sources/bpf-next/lib/crypto/arm64/gf128hash.h`
- Purpose: arm64 acceleration glue for GHASH and POLYVAL.
- Important symbols/config: static keys `have_asimd` and `have_pmull`; `polyval_preparekey_arch()` precomputes 8 powers of `h`; `ghash_mul_arch`, `polyval_mul_arch`, `ghash_blocks_arch`, and `polyval_blocks_arch` select PMULL/ASIMD or generic fallbacks; `gf128hash_mod_init_arch()` probes `ASIMD` and `PMULL`.
- Dependencies: PMULL assembly entry points and generic `polyval_*`/`ghash_*` helpers.
- Integration role: central dispatch/precomputation layer shared by GHASH and POLYVAL users.
- Risks: precomputed `h_powers` ordering is reverse-indexed (`h^8` ... `h^1` with the last slot holding the base key initially); callers and assembly must agree on that exact layout.
- Study notes: a notable fallback is using `pmull_ghash_update_p8()` to implement a single POLYVAL multiply when PMULL is unavailable but ASIMD is available.

## `sources/bpf-next/lib/crypto/arm64/ghash-neon-core.S`
- Purpose: accelerated GHASH update using ASIMD polynomial-multiply-over-bytes strategy.
- Important symbols: `pmull_ghash_update_p8`; helper macros `__pmull_p8*`, `__pmull_pre_p8`, and `__pmull_reduce_p8`.
- Dependencies/config: requires NEON/PMULL-style instructions available on arm64; takes `blocks`, digest accumulator, source, and hash subkey.
- Integration role: block-update backend used by `gf128hash.h` for GHASH and as a fallback building block for POLYVAL multiplication.
- Risks: this is a nontrivial bit-sliced multiply/reduction sequence with several precomputed permutation vectors and folded reductions; difficult to modify safely.
- Study notes: the “p8” naming reflects multiplication over byte-polynomial pieces rather than direct 64x64 PMULL decomposition.

## `sources/bpf-next/lib/crypto/arm64/nh-neon-core.S`
- Purpose: NEON implementation of NH, the universal hash used in Adiantum/HPolyC contexts.
- Important symbols: exported `nh_neon`; `_nh_stride` macro performs one 16-byte stride across four passes in parallel.
- Dependencies/config: assumes `message_len % 16 == 0`; no runtime checks inside assembly.
- Integration role: optional fast path called from `nh.h` for sufficiently large messages.
- Risks: correctness depends on the caller guaranteeing alignment/length semantics described in the comment; no slow-path handling for short or mis-sized buffers here.
- Study notes: the four-pass accumulation (`PASS0_SUMS`..`PASS3_SUMS`) mirrors NH’s multi-pass design and lets one message word feed several keyed products at once.

## `sources/bpf-next/lib/crypto/arm64/nh.h`
- Purpose: arm64 NH dispatch wrapper.
- Important symbols/config: static key `have_neon`; `nh_arch()` only accelerates when `message_len >= 64`, ASIMD is available, and SIMD use is allowed; `nh_mod_init_arch()` probes ASIMD.
- Dependencies: `nh_neon`, SIMD helpers, CPU feature helpers.
- Integration role: avoids paying SIMD setup cost for small NH inputs and hides backend selection from callers.
- Risks: returns `false` rather than performing the operation itself, so higher-level code must always have a generic fallback path.
- Study notes: the size threshold is a performance policy choice, not a correctness requirement of NH itself.

## `sources/bpf-next/lib/crypto/arm64/poly1305-armv8.pl`
- Purpose: Perl generator for arm64 Poly1305 scalar and NEON implementations, plus initialization and emit helpers.
- Important symbols: generated `poly1305_init`, `poly1305_blocks`, `poly1305_emit`, `poly1305_mult`, `poly1305_splat`, and `poly1305_blocks_neon`; the state can be stored either in base-2^64 or base-2^26 form, tracked by a flag field.
- Dependencies/config: adapts to `__KERNEL__`, endianness, and optional `OPENSSL_armcap_P`; NEON path uses PAC/AUT instructions and preserves callee-saved SIMD registers.
- Integration role: provides the arch transform and finalization routines wrapped by `poly1305.h`.
- Risks: mixed-radix state conversion is subtle; the NEON path precomputes powers of `r` lazily into the context and depends on sentinel values. Length thresholds and odd-block handling are intertwined with radix conversion.
- Study notes: the file’s big idea is switching between compact base-2^64 scalar math and base-2^26 NEON-friendly vector math.

## `sources/bpf-next/lib/crypto/arm64/poly1305.h`
- Purpose: arm64 Poly1305 dispatch layer.
- Important symbols/config: static key `have_neon`; `poly1305_blocks()` chooses NEON or scalar `poly1305_blocks_arm64`; `poly1305_mod_init_arch()` probes ASIMD.
- Dependencies: Poly1305 assembly entry points and SIMD helpers.
- Integration role: central place where Poly1305 block processing becomes arch-specific.
- Risks: only block processing is dispatched; initialization and final emission are always done by the generated helpers. Callers must pass `padbit` exactly as expected by the transform.
- Study notes: this wrapper is intentionally minimal because most Poly1305 complexity lives in the generated assembly.

## `sources/bpf-next/lib/crypto/arm64/polyval-ce-core.S`
- Purpose: POLYVAL multiplication and block hashing using ARMv8 PMULL/crypto instructions.
- Important symbols: `karatsuba1`, `karatsuba2`, `montgomery_reduction`, `full_stride`, `partial_stride`; exported `polyval_mul_pmull` and `polyval_blocks_pmull`; `.Lgstar` holds the reduction polynomial helper constant.
- Dependencies/config: requires `.arch armv8-a+crypto`; assumes the key powers array is laid out as `h^8 ... h^1`.
- Integration role: high-performance POLYVAL backend used by `gf128hash.h`.
- Risks: the code exploits Montgomery-form algebra and 8-block batching; understanding correctness requires following both the Karatsuba split and the reduction derivation in the comments. Any key-power ordering mismatch breaks everything.
- Study notes: the comments are unusually strong here and worth reading first; they explain both the finite-field math and why batching 8 blocks amortizes reduction cost.

## `sources/bpf-next/lib/crypto/arm64/sha1-ce-core.S`
- Purpose: arm64 SHA-1 transform using ARMv8 SHA1 instructions.
- Important symbols: `add_only`, `add_update`, `loadrc`; exported `sha1_ce_transform`.
- Dependencies/config: requires `.arch armv8-a+crypto`; constants are built with `movz/movk` instead of read from memory.
- Integration role: sole arm64 accelerated SHA-1 backend used by `sha1.h`.
- Risks: uses alternating “ev/od” macro variants to ping-pong temporary vectors and scalar lanes; this is compact but easy to mis-trace.
- Study notes: relative to the arm32 CE file, this version is cleaner because it can use AArch64 register width and direct crypto mnemonics.

## `sources/bpf-next/lib/crypto/arm64/sha1.h`
- Purpose: arm64 SHA-1 dispatch wrapper.
- Important symbols/config: static key `have_ce`; `sha1_blocks()` picks CE or generic; `sha1_mod_init_arch()` probes the `SHA1` CPU feature.
- Dependencies: `<asm/simd.h>`, `<linux/cpufeature.h>`.
- Integration role: single decision point for arm64 SHA-1 acceleration.
- Risks: unlike arm32 there is no NEON-only middle tier; performance falls straight back to generic when SHA1 instructions or SIMD usability are unavailable.
- Study notes: the policy is simpler than most other hash headers because there is only one accelerated backend.

## `sources/bpf-next/lib/crypto/arm64/sha2-armv8.pl`
- Purpose: Perl generator for arm64 SHA-256 and SHA-512 implementations, including scalar, ARMv8 SHA-instruction, and NEON SHA-256 paths.
- Important symbols: parameterized `BODY_00_xx()` round emitter; `.LK256/.LK512` constant tables; generated `sha256_block_armv8`, `sha256_block_neon`, and shared scalar `sha{256,512}_block_data_order`; `unsha256()` emits raw instruction encodings when needed.
- Dependencies/config: keyed off output filename (`256` vs `512`), `__KERNEL__`, endianness, and `OPENSSL_armcap_P`.
- Integration role: generator for multiple arm64 SHA backends from a single template.
- Risks: output behavior depends on filename and external translator flavor; scalar/NEON/hardware paths coexist and are easy to confuse during maintenance.
- Study notes: the file is best read as a configurable template engine. The SHA-256 NEON path exists because some CPUs outperform the scalar path even without SHA instructions.

## `sources/bpf-next/lib/crypto/arm64/sha256-ce.S`
- Purpose: arm64 SHA-224/256 CE backend plus a specialized two-message finalization helper.
- Important symbols: `sha256_ce_transform`; `load_round_constants`; `do_4rounds_2x`/`do_16rounds_2x`; exported `sha256_ce_finup2x`; static asserts in the header depend on `OFFSETOF_*` constants here.
- Dependencies/config: requires `.arch armv8-a+crypto`; uses a `.rodata` round-constant table.
- Integration role: main accelerated block transform for SHA-256 and an extra high-level helper for hashing two equally-sized messages in parallel during finalization.
- Risks: `sha256_ce_finup2x` has strict preconditions (`len >= 64`, same length for both messages, context layout fixed) and uses careful padding/state duplication logic. Any struct layout drift would break it.
- Study notes: the finup2x routine is more than a block transform; it includes message tail handling and digest emission for two streams interleaved.

## `sources/bpf-next/lib/crypto/arm64/sha256.h`
- Purpose: arm64 SHA-256 dispatch and feature glue, including the 2x finup optimization hook.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sha256_blocks()` selects generic/NEON/CE; `sha256_finup_2x_arch()` exposes the parallel-finalization optimization and unpoisons outputs for KMSAN; `sha256_mod_init_arch()` probes `ASIMD` and `SHA2`.
- Dependencies: generic SHA-256 context layout, KMSAN, SIMD helpers, CPU features.
- Integration role: central architecture hook for both normal block hashing and the specialized dual-message finalization path.
- Risks: `sha256_finup_2x_arch()` requires `len <= INT_MAX` and assumes exact struct offsets via `static_assert`; it is tightly ABI-coupled to `struct __sha256_ctx`.
- Study notes: this header is broader than the normal dispatch wrappers because it exposes both a block-level accelerator and an algorithm-level optimization.

## `sources/bpf-next/lib/crypto/arm64/sha3-ce-core.S`
- Purpose: arm64 SHA-3/Keccak-f transform using ARMv8.2 SHA-3 instructions.
- Important symbols: custom instruction macros `eor3`, `rax1`, `bcax`, `xar`; exported `sha3_ce_transform`; `.Lsha3_rcon` contains 24 Keccak round constants.
- Dependencies/config: requires CPUs with SHA-3 instructions; block size is a runtime parameter expected to be one of a fixed set of absorb rates.
- Integration role: shared backend for SHA3-224/256/384/512 and SHAKE absorb/permutation operations.
- Risks: block-size branching only covers supported rates and assumes callers never pass anything else. The same routine is also reused for bare Keccak-f by feeding zero blocks.
- Study notes: the file explicitly implements the Keccak round steps via SHA-3 extension instructions rather than a conventional scalar lane permutation.

## `sources/bpf-next/lib/crypto/arm64/sha3.h`
- Purpose: arm64 SHA-3 dispatch wrapper.
- Important symbols/config: static key `have_sha3`; `sha3_absorb_blocks()` and `sha3_keccakf()` select CE or generic; `sha3_mod_init_arch()` probes `SHA3`.
- Dependencies: SIMD helpers and generic SHA-3 helpers.
- Integration role: exposes both absorb and permutation acceleration behind the generic SHA-3 API.
- Risks: `sha3_keccakf()` relies on the convention that running `sha3_ce_transform()` on one zero block yields a plain Keccak-f permutation; that contract is encoded only in comments and the implementation pattern.
- Study notes: this is one of the few wrappers where the same backend entry point is repurposed for both absorb and standalone permutation.

## `sources/bpf-next/lib/crypto/arm64/sha512-ce-core.S`
- Purpose: arm64 SHA-384/SHA-512 transform using ARMv8 SHA-512 instructions.
- Important symbols: `.Lsha512_rcon`; `dround` macro; exported `sha512_ce_transform`.
- Dependencies/config: uses `.arch armv8-a+sha3` because assemblers gate SHA-512 mnemonics under the “sha3” feature name; processes 64-bit words in vector registers.
- Integration role: accelerated SHA-512 backend selected by `sha512.h`.
- Risks: assembler feature naming is explicitly non-intuitive and toolchain-sensitive. The round macro pipelines message schedule updates and state transitions tightly, so small edits are risky.
- Study notes: the long comment about `.arch ... +sha3` is operationally important; it explains a build-time portability trap, not algorithm behavior.

## `sources/bpf-next/lib/crypto/arm64/sha512.h`
- Purpose: arm64 SHA-512 dispatch wrapper.
- Important symbols/config: static key `have_sha512_insns`; `sha512_blocks()` selects CE or generic; `sha512_mod_init_arch()` probes `SHA512`.
- Dependencies: SIMD helpers, CPU feature helpers.
- Integration role: enables SHA-512 instruction use only when the feature exists and SIMD is usable in current context.
- Risks: no intermediate NEON path exists here, so there are only two performance tiers.
- Study notes: the static key name emphasizes instruction availability rather than a generic “have_ce”, likely because SHA-512 feature naming/toolchain support is special.

## `sources/bpf-next/lib/crypto/arm64/sm3-ce-core.S`
- Purpose: arm64 SM3 transform using ARMv8.2 SM3 instructions.
- Important symbols: custom instruction macros `sm3partw1`, `sm3partw2`, `sm3ss1`, `sm3tt1a/b`, `sm3tt2a/b`; `round` and `qround`; exported `sm3_ce_transform`; `.Lt` stores the two SM3 T constants.
- Dependencies/config: requires the SM3 extension; state is byte-reversed on load/store to match instruction expectations.
- Integration role: preferred SM3 backend chosen by `sm3.h` when the SM3 feature is present.
- Risks: `qround` mutates message schedule vectors while advancing state, so the dependency graph is dense. Endianness handling is split between full-word `rev32` on input and `rev64`/`ext` on state.
- Study notes: the transform processes four rounds at a time through `qround`, pairing message expansion and state update similarly to SHA CE backends.

## `sources/bpf-next/lib/crypto/arm64/sm3-neon-core.S`
- Purpose: arm64 NEON-only SM3 implementation for CPUs with ASIMD but without SM3 instructions.
- Important symbols: large macro system around `R1`, `R2`, `LOAD_W_VEC_*`, and `SCHED_W_*`; exported `sm3_neon_transform`; `.LKtable` contains pre-rotated round constants.
- Dependencies/config: requires NEON; uses a substantial stack frame for expanded message words.
- Integration role: fallback accelerated SM3 backend under `sm3.h`.
- Risks: extremely macro-heavy and schedule-sensitive. The code interleaves round execution, message expansion, stack buffering, and next-block preload; this is powerful but hard to audit.
- Study notes: unlike the CE version, this file explicitly implements SM3 boolean functions `FF`/`GG`, `P0` behavior, and message expansion.

## `sources/bpf-next/lib/crypto/arm64/sm3.h`
- Purpose: arm64 SM3 dispatch wrapper.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sm3_blocks()` selects CE, NEON, or generic; `sm3_mod_init_arch()` probes `ASIMD` and `SM3`.
- Dependencies: SIMD helpers, CPU feature helpers, SM3 assembly entry points.
- Integration role: standard three-tier arm64 hash dispatch: generic, vector fallback, or dedicated instructions.
- Risks: like other wrappers, SIMD safety gates are runtime-sensitive; CE is nested under the NEON-enabled branch.
- Study notes: this mirrors the SHA-256 arm64 policy structure more than SHA-1/SHA-512.

## `sources/bpf-next/lib/crypto/blake2b.c`
- Purpose: generic BLAKE2b hash/PRF implementation with optional arch override hook via `blake2b.h`.
- Important symbols: `blake2b_sigma`, `blake2b_increment_counter()`, `blake2b_compress_generic()`, `blake2b_update()`, `blake2b_final()`, and conditional `blake2b_mod_init()`.
- Dependencies/config: includes generic headers plus optional `CONFIG_CRYPTO_LIB_BLAKE2B_ARCH` override, where `blake2b_compress` may be redefined by an arch header.
- Integration role: provides the portable implementation and the stable API surface; arch code only replaces the compression primitive and may add module init hooks.
- Risks: `blake2b_update()` computes `nblocks = DIV_ROUND_UP(inlen, BLAKE2B_BLOCK_SIZE)` then compresses `nblocks - 1`; that logic intentionally leaves one block buffered, but it is easy to misread. `blake2b_final()` converts state to little-endian in place before copying and then wipes the context.
- Study notes: on 64-bit kernels the round loop is unrolled specifically to constant-fold `blake2b_sigma` indices; that is the main generic-code optimization here.
