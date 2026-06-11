## `sources/bpf-next/arch/x86/crypto/aria-aesni-avx2-asm_64.S`
Purpose: AVX2 32-way ARIA block/CTR implementation for x86-64, with both AES-NI-based S-box emulation and GFNI-based fast paths. It exposes encrypt/decrypt/CTR entry points for 32 parallel blocks and internal helpers for shared round logic.

Important symbols/configuration: `__aria_aesni_avx2_crypt_32way` is the main 32-block core; `aria_aesni_avx2_{encrypt,decrypt,ctr_crypt}_32way` are public wrappers; `__aria_aesni_avx2_gfni_crypt_32way` and `aria_aesni_avx2_gfni_*` are GFNI variants. Round structure is encoded by macros `aria_fo`, `aria_fe`, `aria_ff` and GFNI counterparts. `ARIA_CTX_rounds(CTX)`, `ARIA_CTX_enc_key(CTX)`, `ARIA_CTX_dec_key(CTX)` come from generated offsets. Data layout is byte-sliced through `byteslice_16x16b`/`debyteslice_16x16b`; CTR uses `__aria_aesni_avx2_ctr_gen_keystream_32way`.

Dependencies: Linux asm linkage/frame macros, x86 vector ISA, AES instructions, optional GFNI, and ARIA context layout from `asm-offsets.h`. The AES-NI S-box path depends on embedded shuffle/affine tables in `.rodata`.

Integration role: This is the low-level engine called by the AVX/AVX2/AVX512 glue drivers. CTR mode here only generates/encrypts keystream blocks; higher-level C glue manages request walking and tail handling.

Risks: Highly macro-dense register choreography is fragile; output register ordering is non-obvious and must match glue `write_output` usage exactly. CTR carry handling splits into fast and overflow-safe paths, so counter update bugs would be subtle. The AES-NI and GFNI paths must stay behaviorally identical across 12/14/16-round ARIA.

Study notes: Trace data flow in three phases: `inpack16_pre/post` load+byteslice, round macros mutate two 8-way halves via temporary memory, then `debyteslice_16x16b` restores block order. The S-box implementation is easier to read by comparing `aria_sbox_8way` and `aria_sbox_8way_gfni` side by side.

## `sources/bpf-next/arch/x86/crypto/aria-avx.h`
Purpose: Shared declarations/constants for ARIA SIMD backends.

Important symbols/configuration: Parallel widths are fixed by `ARIA_AESNI_PARALLEL_BLOCKS` = 16, `ARIA_AESNI_AVX2_PARALLEL_BLOCKS` = 32, `ARIA_GFNI_AVX512_PARALLEL_BLOCKS` = 64, with matching byte sizes. It declares all AVX, AVX2, and AVX512 assembly entry points. `struct aria_avx_ops` is the runtime dispatch table used by glue modules.

Dependencies: `linux/types.h` and ARIA block size macros from included crypto headers elsewhere.

Integration role: C glue files populate `aria_avx_ops` based on CPU features, then call through it in ECB/CTR walkers. This header is the ABI contract between C and assembly.

Risks: The function-pointer table includes 16/32/64-way slots; partial initialization would break runtime dispatch. There is no compile-time guard here tying a specific glue module to a specific subset of filled function pointers.

Study notes: This file is the best map of backend surface area before diving into assembly.

## `sources/bpf-next/arch/x86/crypto/aria-gfni-avx512-asm_64.S`
Purpose: AVX512+GFNI 64-way ARIA backend. It scales the byte-sliced ARIA design to 64 parallel blocks using `zmm` registers and GFNI affine instructions.

Important symbols/configuration: `__aria_gfni_avx512_crypt_64way` is the shared encrypt/decrypt core; public wrappers are `aria_gfni_avx512_{encrypt,decrypt,ctr_crypt}_64way`. `aria_ark_16way`, `aria_sbox_16way_gfni`, `aria_fe_gfni`, `aria_fo_gfni`, `aria_ff_gfni` operate on sixteen byte-sliced lanes at once. CTR keystream generation is handled by `__aria_gfni_avx512_ctr_gen_keystream_64way`; it uses `add_le128` plus mask register `%k1` for 128-bit carry propagation.

Dependencies: AVX512F/VL, GFNI, Linux asm scaffolding, and ARIA context offsets. Embedded tables provide shuffle masks and GFNI affine matrices/constants.

Integration role: This is the highest-throughput ARIA backend, used by the AVX512 glue module and layered with 32-way and 16-way GFNI fallbacks for smaller chunks.

Risks: Counter generation relies on mixed scalar/vector state updates; correctness around 64-block carry boundaries is critical. `aria_sbox_8way_gfni` and `aria_sbox_16way_gfni` duplicate logic across widths, increasing maintenance burden. Output register ordering is intentionally permuted and must stay aligned with glue writers.

Study notes: Compared with the AVX2 file, the core algorithm is the same but widened: `vmovdqu64`, `vpxorq`, `vbroadcasti64x2`, mask registers, and 64-byte strides reveal the scaling strategy.

## `sources/bpf-next/arch/x86/crypto/aria_aesni_avx2_glue.c`
Purpose: Linux skcipher glue for the AVX2/AES-NI ARIA backend, with optional GFNI dispatch.

Important symbols/configuration: `aria_ops` is filled at module init. `struct aria_avx2_request_ctx` stores a 32-way keystream buffer sized by `ARIA_AESNI_AVX2_PARALLEL_BLOCK_SIZE`. ECB helpers use `ECB_BLOCK` in descending width order: 32-way, then 16-way, then scalar `aria_encrypt`/`aria_decrypt`. CTR uses `kernel_fpu_begin/end` around SIMD calls and falls back to scalar block/tail processing.

Dependencies: `crypto/aria.h`, `ecb_cbc_helpers.h`, assembly entry points from `aria-avx.h`, x86 feature detection, and the skcipher walk API.

Integration role: Registers `ecb(aria)` and `ctr(aria)` with priority 500 for AVX2-capable systems. It is the runtime bridge from the crypto API to the 32-way assembler core.

Risks: Request walking mixes large SIMD chunks with scalar tail code; IV and keystream handling must remain consistent across boundaries. The file assumes 16-way functions are available too, because 32-way processing falls back to them. Module init only checks AVX/AVX2/AES/OSXSAVE; GFNI is optional and changes the function table.

Study notes: The control flow is straightforward: feature probe, populate ops, register algorithms. The real logic worth reading is `aria_avx2_ctr_encrypt`, because it shows how the assembly CTR primitive is expected to behave.

## `sources/bpf-next/arch/x86/crypto/aria_aesni_avx_glue.c`
Purpose: Linux skcipher glue for the 16-way AVX/AES-NI ARIA backend, again with optional GFNI dispatch.

Important symbols/configuration: `struct aria_avx_request_ctx` stores a 16-way keystream buffer. ECB only uses 16-way then scalar fallback. CTR advertises `walksize = 16 * ARIA_BLOCK_SIZE`, unlike the AVX2/AVX512 drivers which use large reqsize flags and larger buffers.

Dependencies: Same crypto API pieces as the AVX2 glue, but only AVX/YMM and AES are required.

Integration role: Registers lower-priority `ecb-aria-avx` / `ctr-aria-avx` algorithms (priority 400), serving as the SIMD fallback when AVX2/AVX512 backends are unavailable.

Risks: Function-pointer initialization is narrower here; only 16-way slots are populated. Since CTR uses the same scalar fallback pattern as AVX2, mismatch between assembly keystream semantics and walker expectations would affect both modules.

Study notes: This file is a simpler version of the AVX2 glue and useful as the baseline for comparing how the backend hierarchy widens.

## `sources/bpf-next/arch/x86/crypto/aria_gfni_avx512_glue.c`
Purpose: Linux skcipher glue for the AVX512/GFNI 64-way ARIA backend.

Important symbols/configuration: `struct aria_avx512_request_ctx` allocates a 64-way keystream buffer. ECB and CTR consume data in 64-way, 32-way, 16-way, then scalar tiers through `aria_ops`. Init requires `AVX`, `AVX2`, `AVX512F`, `AVX512VL`, `GFNI`, and `OSXSAVE`, and checks `XFEATURE_MASK_AVX512` in addition to SSE/YMM.

Dependencies: Same crypto API helpers, plus the AVX/GFNI assembly tiers declared in `aria-avx.h`.

Integration role: Highest-priority ARIA skcipher registration in this subset (`cra_priority = 600`). It composes the full ARIA SIMD stack by filling 16/32/64-way ops all at once.

Risks: The module hard-requires GFNI, so systems with AVX512 but no GFNI fall back entirely to lower modules. CTR request context is large; callers depend on `CRYPTO_ALG_SKCIPHER_REQSIZE_LARGE`.

Study notes: This file shows the intended backend ladder most clearly: 64-way AVX512 first, then reuse of the GFNI AVX2 and AVX implementations for residual work.

## `sources/bpf-next/arch/x86/crypto/blowfish-x86_64-asm_64.S`
Purpose: x86-64 assembly implementation of Blowfish for single-block and 4-way parallel operation.

Important symbols/configuration: Context offsets `p`, `s0..s3` describe the Blowfish key schedule layout. `blowfish_enc_blk` and `blowfish_dec_blk` are scalar entry points. `blowfish_enc_blk_4way` and `__blowfish_dec_blk_4way` process four 64-bit blocks in parallel; the decrypt variant optionally performs CBC xor depending on `%rcx`.

Dependencies: Linux linkage macros and the in-memory `struct bf_ctx` layout from generic Blowfish code.

Integration role: Provides the hot encryption/decryption primitives used by the C glue for cipher, ECB, and CBC modes.

Risks: Scalar code preserves `%r12` manually; 4-way code saves `%rbx/%r12/%rcx/%rdx` explicitly, so calling-convention mistakes would be catastrophic. The 4-way CBC path relies on original ciphertext still being available on the stack and in memory.

Study notes: `F()`/`F4()` show the endian/byte extraction pattern clearly. The 4-way implementation is not SIMD; it exploits instruction-level parallelism across general-purpose registers.

## `sources/bpf-next/arch/x86/crypto/blowfish_glue.c`
Purpose: Crypto API glue for the Blowfish assembly backend.

Important symbols/configuration: Registers both a legacy cipher algorithm (`blowfish-asm`) and skcipher ECB/CBC algorithms. ECB prefers `blowfish_enc_blk_4way` / `blowfish_dec_ecb_4way`, CBC decrypt prefers `blowfish_dec_cbc_4way`, while CBC encrypt remains scalar. `force` module parameter overrides CPU blacklisting.

Dependencies: Blowfish generic key schedule/types, `ecb_cbc_helpers.h`, the assembly entry points, and x86 CPU vendor/model information.

Integration role: Publishes accelerated Blowfish implementations and prevents use on Pentium 4 by default because the 64-bit rotate-heavy assembly is known to underperform there.

Risks: CBC encrypt has no parallel path in this file, so performance is asymmetric. The blacklist is heuristic and vendor/model specific; forcing load may hurt performance but not correctness.

Study notes: This is a conventional glue layer; the most distinctive logic is `is_blacklisted_cpu()` and the split between cipher API and skcipher API registration.

## `sources/bpf-next/arch/x86/crypto/camellia-aesni-avx-asm_64.S`
Purpose: 16-way Camellia implementation using AVX + AES-NI, with ECB encrypt/decrypt and CBC decrypt entry points.

Important symbols/configuration: `roundsm16` is the core byte-sliced round macro; it uses AES `vaesenclast` plus pre/post transform tables to emulate Camellia S-boxes. `fls16` implements Camellia FL/FLinv layers on byte-sliced state. Public entries are `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, and `camellia_cbc_dec_16way`; shared cores are `__camellia_enc_blk16` / `__camellia_dec_blk16`. `key_length(CTX)` selects 24- vs 32-subkey schedule depth.

Dependencies: Camellia key schedule layout (`key_table`, `key_length`), Linux frame/linkage macros, and embedded transform/shuffle constants.

Integration role: SIMD backend used by AVX glue and as a fallback tier under the AVX2 glue.

Risks: Output order is intentionally permuted and must match `write_output` call sites. CBC decrypt uses temporary stack storage when `dst == src`; aliasing bugs here would be hard to detect. The code depends on complex table-driven AES/Camellia isomorphisms.

Study notes: Read `roundsm16`, then `two_roundsm16`/`enc_rounds16`/`dec_rounds16`; they explain the whole design. FL layers are separate and easier to reason about than the S-box transform.

## `sources/bpf-next/arch/x86/crypto/camellia-aesni-avx2-asm_64.S`
Purpose: 32-way Camellia backend using AVX2 + AES-NI, extending the 16-way byte-sliced design.

Important symbols/configuration: `roundsm32`, `fls32`, `enc_rounds32`, `dec_rounds32`, `__camellia_{enc,dec}_blk32`, and public `camellia_ecb_{enc,dec}_32way`, `camellia_cbc_dec_32way`. It uses `vzeroupper` at public boundaries, broadcasts 64-bit whitening keys with `vpbroadcastq`, and stores 32-byte slices to temporary memory.

Dependencies: Same Camellia context layout and transform tables as the AVX version, widened to YMM registers.

Integration role: High-throughput ECB/CBC-decrypt engine for the AVX2 Camellia glue module.

Risks: CBC decrypt has two temporary-buffer modes depending on `dst == src`; the xor stage uses carefully shifted source offsets and a saved first block in `(%rax)`. As with the AVX version, register/output permutation is subtle and tightly coupled to glue expectations.

Study notes: This file mirrors the AVX version closely, so diffing `roundsm16` vs `roundsm32` is the fastest way to understand the AVX2 scaling.

## `sources/bpf-next/arch/x86/crypto/camellia-x86_64-asm_64.S`
Purpose: Scalar and 2-way x86-64 assembly implementation of Camellia block encrypt/decrypt.

Important symbols/configuration: External S-box tables `camellia_sp*` are consumed by `roundsm`/`roundsm2`. Public entries are `__camellia_enc_blk`, `camellia_dec_blk`, `__camellia_enc_blk_2way`, `camellia_dec_blk_2way`. The scalar encrypt entry accepts a `bool xor` flag in `%rcx`, enabling xor-on-write for CBC-style use. `key_length(CTX)` decides whether 24 or 32 subkeys are active.

Dependencies: Linux linkage/CFI macros, the `camellia_ctx` layout, and the S-box arrays defined in C.

Integration role: Baseline optimized engine and fallback below the AES-NI vectorized Camellia implementations. The 2-way path is also reused by CBC helpers in C glue.

Risks: The code mixes endian conversions, 64-bit rotates, and split 128-bit state in GPR pairs; maintenance is non-trivial. The same symbol family implements both plain write and xor-write behavior, so callers must pass the right flag.

Study notes: `enc_inpack`/`enc_outunpack` and their decrypt counterparts are the cleanest place to understand block layout. The 2-way path is structurally duplicated rather than abstracted.

## `sources/bpf-next/arch/x86/crypto/camellia.h`
Purpose: Shared Camellia definitions and assembler prototypes.

Important symbols/configuration: Defines key/block sizes, `CAMELLIA_TABLE_BYTE_LEN`, and `CAMELLIA_PARALLEL_BLOCKS` = 2. `struct camellia_ctx` holds the expanded `key_table` plus `key_length`. It declares scalar, 2-way, 16-way, and CBC helper entry points, and provides inline wrappers around xor/non-xor encrypt assembly symbols.

Dependencies: `crypto/b128ops.h`, `linux/crypto.h`, `linux/kernel.h`.

Integration role: ABI boundary between Camellia assembly and C glue. The inline wrappers hide the `bool xor` parameter used by assembly.

Risks: The context layout is baked into multiple assembly files; any change here is ABI-sensitive. The header exposes only 16-way AES-NI functions, while 32-way AVX2 functions are declared privately in glue.

Study notes: This is the canonical map of Camellia backend entry points and context structure.

## `sources/bpf-next/arch/x86/crypto/camellia_aesni_avx2_glue.c`
Purpose: Crypto API glue for AVX2/AES-NI Camellia.

Important symbols/configuration: Defines two width constants locally: 16-way and 32-way. ECB falls back in order 32-way, 16-way, 2-way, scalar. CBC decrypt does the same; CBC encrypt remains scalar. Init checks AVX, AVX2, AES, and OSXSAVE before registering `ecb-camellia-aesni-avx2` / `cbc-camellia-aesni-avx2` at priority 500.

Dependencies: `camellia.h`, `ecb_cbc_helpers.h`, assembly entry points for 32-way operations declared in this file.

Integration role: High-priority Camellia skcipher provider on AVX2-capable machines.

Risks: Only decrypt has wide CBC paths; encrypt never uses vector backends here. The width constants are local rather than sourced from a shared header, so drift is possible if assembly widths change.

Study notes: This file is the Camellia analogue of `aria_aesni_avx2_glue.c`, but without CTR mode or runtime dispatch tables.

## `sources/bpf-next/arch/x86/crypto/camellia_aesni_avx_glue.c`
Purpose: Crypto API glue for AVX/AES-NI Camellia 16-way backends.

Important symbols/configuration: Exports 16-way assembly symbols, registers `ecb-camellia-aesni` / `cbc-camellia-aesni` at priority 400, and uses fallback order 16-way, 2-way, scalar for ECB and CBC decrypt.

Dependencies: `camellia.h`, `ecb_cbc_helpers.h`, x86 feature checks for AVX/AES/OSXSAVE.

Integration role: Mid-tier SIMD Camellia provider below the AVX2 module.

Risks: Like the AVX2 glue, CBC encrypt remains scalar. Exported symbols make this module a provider for other in-kernel code, so its ABI matters beyond local registration.

Study notes: Mostly identical to the AVX2 glue minus the 32-way tier and associated CPU check.

## `sources/bpf-next/arch/x86/crypto/camellia_glue.c`
Purpose: Core Camellia implementation and generic assembly glue: key schedule generation, S-box table definitions, scalar/2-way crypto registration, and shared helper exports.

Important symbols/configuration: Defines eight `camellia_sp*` S-box tables used by assembly. Key expansion is in `camellia_setup128`, `camellia_setup192`, `camellia_setup256`, with shared post-processing in `camellia_setup_tail`; `__camellia_setkey` is exported. `camellia_decrypt_cbc_2way` handles the 2-block CBC post-xor helper. Registers both cipher and skcipher ECB/CBC algorithms at priorities 200/300. `force` bypasses Pentium 4 blacklist.

Dependencies: `get_unaligned_be64`, `crypto_xor`, skcipher helpers, and the assembly symbols declared in `camellia.h`.

Integration role: Supplies the authoritative Camellia key schedule and baseline optimized algorithms; higher SIMD modules layer on top of this ABI and reuse its exports/tables.

Risks: Key schedule code is performance-critical and correctness-critical; `camellia_setup_tail` rewrites and absorbs subkeys in a non-obvious way. The 192-bit schedule is implemented by complementing the final 64 bits into a synthetic 256-bit key buffer, so studying that transformation is important.

Study notes: Read `__camellia_setkey` and the three setup functions before the assembly files; they explain why assembly accesses `key_table` in the patterns it does. `camellia_decrypt_cbc_2way` is also the clearest example of how the 2-way decrypt primitive orders its outputs.

## `sources/bpf-next/arch/x86/crypto/cast5-avx-x86_64-asm_64.S`
Purpose: 16-way AVX Cast5 backend for ECB encrypt/decrypt and CBC decrypt.

Important symbols/configuration: `__cast5_enc_blk16` / `__cast5_dec_blk16` are the shared 16-block cores; public wrappers are `cast5_ecb_{enc,dec}_16way` and `cast5_cbc_dec_16way`. Round logic is built from `F1_2`, `F2_2`, `F3_2`, which vectorize the arithmetic/rotate portion and then spill lane halves into GPRs for S-box lookups. `rr` in the context controls whether rounds 13-16 are present, matching Cast5’s variable-round configuration.

Dependencies: External S-box tables `cast_s1..cast_s4`, Linux frame/linkage macros, and Cast5 context layout (`km`, `kr`, `rr`).

Integration role: High-throughput Cast5 primitive intended for glue code elsewhere in the tree; this subset only shows the backend itself.

Risks: The hybrid SIMD/GPR lookup design is intricate and register-heavy. Decrypt preloads rotation keys differently (`dec_preload_rkr`) and conditionally skips the initial four rounds if `rr` says the cipher is reduced-round; that branch is easy to misread. CBC decrypt xors with prior ciphertext using a packed shift pattern, so block ordering must stay exact.

Study notes: Start with `round` plus `F_head`/`F_tail`; they show how two blocks are processed per vector lane pair. The `inpack_blocks`/`outunpack_blocks` helpers explain the transposition strategy better than the round macros do.
