## `sources/bpf-next/arch/x86/crypto/cast5_avx_glue.c`
Purpose: registers AVX-backed `ecb(cast5)` and `cbc(cast5)` skcipher implementations and routes bulk work to 16-way assembly helpers, with scalar fallbacks for leftovers.

Important symbols/configuration: `CAST5_PARALLEL_BLOCKS=16`; `cast5_setkey_skcipher()` forwards to `cast5_setkey`; `ecb_encrypt/decrypt()` and `cbc_decrypt()` use `ECB_*`/`CBC_*` helper macros, while CBC encrypt stays scalar via `__cast5_encrypt`. `cast5_init()` gates module load on `cpu_has_xfeatures(XFEATURE_MASK_SSE | XFEATURE_MASK_YMM)` and registers `cast5_algs` at priority 200.

Dependencies/integration: depends on `<crypto/cast5.h>` for context/key sizes and on [ecb_cbc_helpers.h] for walking/FPU bracketing. The three `asmlinkage` AVX entry points are the ABI boundary to assembly.

Risks/study notes: AVX is only used for sufficiently large requests; small tails drop to scalar. CBC decrypt correctness relies heavily on the helper macro’s in-place handling and IV update rules.

## `sources/bpf-next/arch/x86/crypto/cast6-avx-x86_64-asm_64.S`
Purpose: implements 8-way parallel CAST6 encrypt/decrypt/CBC-decrypt on x86_64 with AVX/XMM registers.

Important symbols/configuration: exported entry points are `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, and `cast6_cbc_dec_8way`; internal cores are `__cast6_enc_blk8` and `__cast6_dec_blk8`. The file builds CAST6 round structure with dense macros: `F1_2/F2_2/F3_2`, `Q/QBAR`, `get_round_keys`, `preload_rkr`, and byte-transpose helpers. Context layout assumptions are hard-coded with `km=0` and `kr=(12*4*4)` plus external S-box symbols `cast_s1..cast_s4`.

Dependencies/integration: includes [glue_helper-asm-avx.S] for `load_8way`, `store_8way`, and `store_cbc_8way`. It expects a `struct cast6_ctx` memory layout matching the offsets used for masking/broadcasting round material.

Risks/study notes: this is ABI-sensitive assembly; any `struct cast6_ctx` layout change would silently break it. CBC decrypt post-processing is split between decrypting blocks here and XOR chaining via `store_cbc_8way`, so read both together when validating mode correctness.

## `sources/bpf-next/arch/x86/crypto/cast6_avx_glue.c`
Purpose: crypto API glue for AVX CAST6 ECB/CBC, dispatching to 8-way assembly for bulk work.

Important symbols/configuration: `CAST6_PARALLEL_BLOCKS=8`; `cast6_setkey_skcipher()` forwards to `cast6_setkey`; ECB and CBC decrypt use vector helpers first and scalar `__cast6_*` fallbacks second. `cast6_algs` registers `ecb-cast6-avx` and `cbc-cast6-avx` at priority 200.

Dependencies/integration: uses [ecb_cbc_helpers.h] for request walking and FPU management; assembly ABI is `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, `cast6_cbc_dec_8way`. Depends on `<crypto/cast6.h>` for block/key sizes and context size.

Risks/study notes: CBC encrypt remains scalar, so performance gains are asymmetric. Feature gating is AVX/YMM-state based, not just CPUID AVX bit checks.

## `sources/bpf-next/arch/x86/crypto/ecb_cbc_helpers.h`
Purpose: shared macro layer that builds high-throughput ECB/CBC skcipher loops without indirect calls, while handling skcipher walking and kernel FPU lifetimes.

Important symbols/configuration: `ECB_WALK_START/END`, `CBC_WALK_START/END`, `ECB_BLOCK`, `CBC_ENC_BLOCK`, and `CBC_DEC_BLOCK`. `do_fpu` is enabled only when request size reaches `fpu_blocks * blocksize`; `kernel_fpu_begin/end()` wrap only the vectorizable portion.

Dependencies/integration: relies on `skcipher_walk_virt()`/`skcipher_walk_done()` and on block helpers passed in by glue files. CBC helpers use `crypto_xor_cpy`, `crypto_xor`, `memcpy`, and a one-block stack buffer for in-place decrypt edge cases.

Risks/study notes: these macros are correctness-critical because they own IV updates, in-place behavior, and FPU transitions. `CBC_DEC_BLOCK` updates `walk.iv` from the last ciphertext block, so vector assembly only needs raw block decryption plus intra-batch XOR where applicable.

## `sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx.S`
Purpose: tiny assembly macro library for 128-bit block ciphers implemented with AVX/XMM registers.

Important symbols/configuration: `load_8way` and `store_8way` move eight 16-byte blocks; `store_cbc_8way` performs CBC decrypt post-XOR against previous ciphertext/IV before storing.

Dependencies/integration: included by CAST6, Serpent AVX, and Twofish AVX assembly. Assumes 128-bit block size and contiguous block layout.

Risks/study notes: `store_cbc_8way` encodes the CBC chaining order explicitly; if block ordering inside a cipher core changes, this helper must still match output register ordering.

## `sources/bpf-next/arch/x86/crypto/glue_helper-asm-avx2.S`
Purpose: AVX2 variant of the shared glue macros for 128-bit block ciphers operating on 16 blocks at a time in YMM registers.

Important symbols/configuration: `load_16way`, `store_16way`, and `store_cbc_16way`. CBC helper constructs the first XOR input by inserting the IV into the upper 128 bits of a temp register, then XORs subsequent lanes against shifted ciphertext positions.

Dependencies/integration: used by AVX2 Serpent and similar 16-way block implementations. Assumes each YMM register holds two 128-bit blocks.

Risks/study notes: the lane/offset math in `store_cbc_16way` is easy to misread; verify ciphertext alignment carefully when auditing CBC output order.

## `sources/bpf-next/arch/x86/crypto/serpent-avx-x86_64-asm_64.S`
Purpose: 8-way AVX/XMM Serpent implementation for ECB and CBC decrypt on x86_64.

Important symbols/configuration: internal cores are `__serpent_enc_blk8_avx` and `__serpent_dec_blk8_avx`; exported wrappers are `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`. The file encodes all Serpent S-boxes and inverse S-boxes as macros (`S0..S7`, `SI0..SI7`), key mixing (`K2`), and linear/inverse linear transforms (`LK2`, `KL2`), with 32 full rounds plus final whitening.

Dependencies/integration: includes [glue_helper-asm-avx.S] for block load/store/CBC post-XOR. Reads round keys directly from the `serpent_ctx` layout via `get_key`.

Risks/study notes: the decryption core outputs registers in a different logical order (`RC/RD/RB/RE`) and wrappers compensate during store; that ordering is an easy review trap. No `vzeroupper` is used because this file stays in XMM space.

## `sources/bpf-next/arch/x86/crypto/serpent-avx.h`
Purpose: small public header for Serpent AVX helpers.

Important symbols/configuration: defines `SERPENT_PARALLEL_BLOCKS 8` and declares `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`.

Dependencies/integration: included by AVX and AVX2 glue so AVX2 code can fall back to the 8-way AVX path for smaller batches.

Risks/study notes: this header fixes the 8-way ABI contract; any signature drift must stay synchronized with assembly and glue modules.

## `sources/bpf-next/arch/x86/crypto/serpent-avx2-asm_64.S`
Purpose: 16-way AVX2/YMM Serpent implementation with ECB encrypt/decrypt and CBC decrypt wrappers.

Important symbols/configuration: internal cores are `__serpent_enc_blk16` and `__serpent_dec_blk16`; exported wrappers are `serpent_ecb_enc_16way`, `serpent_ecb_dec_16way`, and `serpent_cbc_dec_16way`. It mirrors the AVX version’s S-box/linear-transform macro structure, but uses `vpbroadcastd` and YMM registers and emits `vzeroupper` around public entry points.

Dependencies/integration: includes [glue_helper-asm-avx2.S] for 16-way loads/stores/CBC chaining. Glue code chains this with the 8-way AVX implementation for mixed-size workloads.

Risks/study notes: `vzeroupper` is essential here to avoid AVX-SSE transition penalties in mixed call paths. As with the AVX file, decrypt register ordering differs from plaintext ordering and wrappers fix it.

## `sources/bpf-next/arch/x86/crypto/serpent-sse2-i586-asm_32.S`
Purpose: 32-bit i586/SSE2 Serpent implementation processing 4 blocks in parallel.

Important symbols/configuration: exports `__serpent_enc_blk_4way` and `serpent_dec_blk_4way`. Macros implement Serpent round logic, transposition, optional XOR-on-store for encryption (`arg_xor`), and 4-way block packing/unpacking.

Dependencies/integration: paired with [serpent-sse2.h] and [serpent_sse2_glue.c] under `CONFIG_X86_32`. Uses regparm-like stack argument offsets and assumes SSE2/XMM availability.

Risks/study notes: encryption supports an in-place XOR-store mode used by higher-level helpers; decryption does not, so CBC post-processing is handled in C. This file is dense but structurally similar to the x86_64 SSE2 variant.

## `sources/bpf-next/arch/x86/crypto/serpent-sse2-x86_64-asm_64.S`
Purpose: x86_64 SSE2 Serpent implementation processing 8 blocks in parallel.

Important symbols/configuration: exports `__serpent_enc_blk_8way` and `serpent_dec_blk_8way`. It uses paired XMM register banks (`*1`/`*2`) to cover eight blocks and includes optional XOR-store mode on encrypt via `%rcx`.

Dependencies/integration: paired with [serpent-sse2.h] and [serpent_sse2_glue.c] for 64-bit SSE2 acceleration. Uses direct key broadcasts from `serpent_ctx` and local transpose helpers instead of shared AVX glue.

Risks/study notes: decrypt wrapper logic is absent here; CBC-specific chaining for x86_64 SSE2 is done in C. The code path is performance-oriented but avoids AVX state requirements, making it the lower-priority fallback for Serpent vector acceleration.

## `sources/bpf-next/arch/x86/crypto/serpent-sse2.h`
Purpose: architecture-selecting header for Serpent SSE2 helpers.

Important symbols/configuration: on 32-bit, `SERPENT_PARALLEL_BLOCKS=4` and wrappers map to `__serpent_enc_blk_4way`/`serpent_dec_blk_4way`; on 64-bit, `SERPENT_PARALLEL_BLOCKS=8` and wrappers map to `__serpent_enc_blk_8way`/`serpent_dec_blk_8way`. Inline helpers expose uniform `serpent_enc_blk_xway`, `serpent_enc_blk_xway_xor`, and `serpent_dec_blk_xway`.

Dependencies/integration: used by [serpent_sse2_glue.c]. Depends on `struct serpent_ctx` and `bool`.

Risks/study notes: this header hides ABI differences between 32-bit and 64-bit assembly, so it is the key place to understand mode glue portability.

## `sources/bpf-next/arch/x86/crypto/serpent_avx2_glue.c`
Purpose: registers the highest-priority Serpent skcipher implementation in this subset, combining AVX2 16-way, AVX 8-way, and scalar fallback paths.

Important symbols/configuration: `SERPENT_AVX2_PARALLEL_BLOCKS=16`; priority 600; `ecb_encrypt/decrypt()` try 16-way AVX2, then 8-way AVX, then scalar; `cbc_decrypt()` follows the same tiering. `serpent_avx2_init()` requires `AVX2`, `OSXSAVE`, and usable SSE/YMM xstate.

Dependencies/integration: depends on [serpent-avx.h] for 8-way fallback prototypes and on [ecb_cbc_helpers.h] for walk/FPU logic. Assembly entry points are declared locally for 16-way AVX2.

Risks/study notes: the walk macro is initialized with `SERPENT_PARALLEL_BLOCKS` (8) as the FPU threshold, so AVX state can be entered even for requests that only reach the 8-way fallback. Priority layering suggests intended precedence: AVX2 over AVX over SSE2.

## `sources/bpf-next/arch/x86/crypto/serpent_avx_glue.c`
Purpose: registers AVX 8-way Serpent ECB/CBC implementations and exports the 8-way assembly symbols for reuse.

Important symbols/configuration: priority 500; `EXPORT_SYMBOL_GPL` on `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`. ECB and CBC decrypt use `ecb_cbc_helpers.h` macros with 8-block vector chunks then scalar fallback.

Dependencies/integration: sits between AVX2 and SSE2 layers: AVX2 glue includes its header and falls back to these symbols. Uses `__serpent_setkey` into `struct serpent_ctx`.

Risks/study notes: symbol export is the main integration distinction versus CAST/CBC glue files. Feature check only validates SSE/YMM xstate, so actual AVX instruction availability is assumed by platform config/build.

## `sources/bpf-next/arch/x86/crypto/serpent_sse2_glue.c`
Purpose: registers SSE2-based Serpent skcipher implementations and provides C-side CBC decrypt support for x-way decryptors.

Important symbols/configuration: priority 400; `serpent_decrypt_cbc_xway()` handles in-place CBC decrypt by buffering `SERPENT_PARALLEL_BLOCKS - 1` ciphertext blocks, calling `serpent_dec_blk_xway()`, then XORing all but the first block with prior ciphertext. ECB/CBC walking uses shared helper macros.

Dependencies/integration: depends on [serpent-sse2.h] for arch-specific x-way helpers and on [ecb_cbc_helpers.h]. Feature gate is simple `boot_cpu_has(X86_FEATURE_XMM2)`.

Risks/study notes: unlike AVX/AVX2 Serpent, CBC decrypt chaining is not encoded in assembly here. The temporary buffer size changes with architecture because `SERPENT_PARALLEL_BLOCKS` is 4 or 8.

## `sources/bpf-next/arch/x86/crypto/sm4-aesni-avx-asm_64.S`
Purpose: AVX/AES-NI implementation of SM4 for 4-block and 8-block ECB-style transforms plus specialized CTR and CBC-decrypt batch helpers.

Important symbols/configuration: public functions are `sm4_aesni_avx_crypt4`, `sm4_aesni_avx_crypt8`, `sm4_aesni_avx_ctr_enc_blk8`, and `sm4_aesni_avx_cbc_dec_blk8`; internal core is `__sm4_crypt_blk8`. The core trick is affine transforms around `vaesenclast` to emulate the SM4 S-box, with linear mixing and 32 rounds generated by macros.

Dependencies/integration: consumes round key arrays (`const u32 *rk`) produced by SM4 key expansion. CTR helper updates the IV in place; CBC decrypt helper also updates IV with the last ciphertext block.

Risks/study notes: correctness depends on the AES-based S-box emulation tables in `.rodata`; those constants are as important as the code. `vzeroall` is used aggressively, which matters for ABI cleanliness but adds cost.

## `sources/bpf-next/arch/x86/crypto/sm4-aesni-avx2-asm_64.S`
Purpose: AVX2/AES-NI SM4 batch engine for 16-block CTR and CBC decrypt operations plus internal 16-block core.

Important symbols/configuration: internal core `__sm4_crypt_blk16`; exported helpers `sm4_aesni_avx2_ctr_enc_blk16` and `sm4_aesni_avx2_cbc_dec_blk16`. Like the AVX file, it uses affine transforms around AES instructions, but handles YMM lanes and explicit extraction/insertion because `vaesenclast` works on XMM lanes.

Dependencies/integration: used by AVX2 glue for CTR/CBC; reuses the same round-key layout and transform tables as the AVX version. Includes careful CTR increment logic with fast-path low-64-bit carry avoidance and slow-path full 128-bit increment.

Risks/study notes: mixed XMM/YMM handling makes the code harder to audit than the AVX version. The carry-handling split in CTR is a likely hotspot for subtle bugs and worth focused study.

## `sources/bpf-next/arch/x86/crypto/sm4-avx.h`
Purpose: shared SM4 AVX glue header exposing common C helpers and the assembly-callback type.

Important symbols/configuration: `typedef void (*sm4_crypt_func)(const u32 *rk, u8 *dst, const u8 *src, u8 *iv);` plus declarations for `sm4_avx_ecb_encrypt/decrypt`, `sm4_cbc_encrypt`, `sm4_avx_cbc_decrypt`, and `sm4_avx_ctr_crypt`.

Dependencies/integration: central contract between [sm4_aesni_avx_glue.c] and [sm4_aesni_avx2_glue.c]. Higher-level helpers accept a batch size and callback to select AVX or AVX2 assembly.

Risks/study notes: the callback ABI includes mutable `iv`, so mode helpers and assembly must agree on IV update ownership.

## `sources/bpf-next/arch/x86/crypto/sm4_aesni_avx2_glue.c`
Purpose: registers AVX2/AES-NI SM4 ECB/CBC/CTR skciphers and reuses common AVX C helpers for most control flow.

Important symbols/configuration: `SM4_CRYPT16_BLOCK_SIZE = SM4_BLOCK_SIZE * 16`; ECB routes to shared `sm4_avx_ecb_encrypt/decrypt`, CBC decrypt to `sm4_avx_cbc_decrypt(..., sm4_aesni_avx2_cbc_dec_blk16)`, CTR to `sm4_avx_ctr_crypt(..., sm4_aesni_avx2_ctr_enc_blk16)`. All three algorithms use priority 500 and `walksize` 16 blocks.

Dependencies/integration: depends on [sm4-avx.h] common helpers and AVX2 assembly callbacks. Feature gate requires AVX, AVX2, AES, OSXSAVE, and usable SSE/YMM xstate.

Risks/study notes: ECB is shared with AVX glue and only differs by batch size limits at the registration/callback layer. Because blocksize is 1 for CTR, chunksize/walksize become important crypto API tuning fields.

## `sources/bpf-next/arch/x86/crypto/sm4_aesni_avx_glue.c`
Purpose: common AVX/AES-NI SM4 implementation layer plus module registration for AVX-width ECB/CBC/CTR.

Important symbols/configuration: `SM4_CRYPT8_BLOCK_SIZE`; assembly entry points for 4-block, 8-block, CTR8, CBC-dec8; exported helper APIs `sm4_avx_ecb_encrypt/decrypt`, `sm4_cbc_encrypt`, `sm4_avx_cbc_decrypt`, `sm4_avx_ctr_crypt`. ECB decrypt/encrypt use FPU only around vector batches, CBC encrypt stays scalar, CBC/CTR tails are handled in C with 8-block temporary keystream buffers.

Dependencies/integration: [sm4_aesni_avx2_glue.c] reuses the exported common helpers with different batch callbacks. Depends on SM4 core helpers `sm4_expandkey`, `sm4_crypt_block`, and `crypto_inc`.

Risks/study notes: CBC decrypt tail handling walks blocks backwards after batch decryption to preserve chaining, which is subtle but visible. CTR helper has a special last-walk partial-byte tail path guarded by `walk.nbytes == walk.total`, so tail semantics depend on skcipher walk behavior.

## `sources/bpf-next/arch/x86/crypto/twofish-avx-x86_64-asm_64.S`
Purpose: 8-way AVX/XMM Twofish implementation with ECB encrypt/decrypt and CBC decrypt wrappers.

Important symbols/configuration: internal cores `__twofish_enc_blk8` and `__twofish_dec_blk8`; exported wrappers `twofish_ecb_enc_8way`, `twofish_ecb_dec_8way`, `twofish_cbc_dec_8way`. Hard-coded context offsets (`s0..s3`, `w`, `k`) describe Q-table, whitening keys, and round subkeys. Round logic is built from lookup-heavy macros `G`, `encrypt_round/decrypt_round`, `encrypt_cycle/decrypt_cycle`, with transpose-based block packing.

Dependencies/integration: includes [glue_helper-asm-avx.S] for loads/stores/CBC chaining. Context layout must match `struct twofish_ctx`.

Risks/study notes: output block order changes across encryption/decryption cores and wrappers correct it at store time. Table lookups dominate the design, so cache behavior matters more than pure SIMD width.

## `sources/bpf-next/arch/x86/crypto/twofish-i586-asm_32.S`
Purpose: classic 32-bit scalar assembly Twofish encrypt/decrypt block implementation.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`. Macros encode input/output whitening and per-round table lookups over context offsets `s0..s3`, `w`, `k`; encryption and decryption each run 16 rounds with special last-round handling.

Dependencies/integration: paired with [twofish_glue.c] for the base `twofish-asm` cipher and also declared in [twofish.h] for higher-level mode glue. Uses stack-based cdecl-like parameter offsets.

Risks/study notes: return value is hardcoded to `1`, which matters only if callers expect this legacy ABI. This is the scalar fallback foundation for the parallel variants.

## `sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64-3way.S`
Purpose: x86_64 3-way parallel Twofish implementation used as a mid-sized bulk path between scalar and AVX.

Important symbols/configuration: exports `__twofish_enc_blk_3way` and `twofish_dec_blk_3way`. It packs each 128-bit block into paired 64-bit registers, runs combined `g1g2_3` round macros, and supports optional XOR-on-store for encryption via a boolean argument.

Dependencies/integration: used by [twofish_glue_3way.c] and indirectly by [twofish_avx_glue.c] for 3-block leftovers. Assumes the same context table layout as other Twofish assembly.

Risks/study notes: comments explicitly frame this as a tradeoff: more 64-bit rotates/shifts to unlock parallelism. The unusual 3-block granularity explains why mode glue has a dedicated CBC helper instead of reusing generic AVX CBC post-processing.

## `sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64.S`
Purpose: x86_64 scalar Twofish encrypt/decrypt block implementation.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`; uses direct register rotations, table lookups, and whitening macros with the same `s0..s3/w/k` offsets as other Twofish files. The last round prepares output whitening/state layout slightly differently.

Dependencies/integration: base implementation used by [twofish_glue.c], by 3-way/AVX glue for scalar leftovers, and declared in [twofish.h]. Includes `<linux/cfi_types.h>` and `<asm/asm-offsets.h>` for symbol/ABI support.

Risks/study notes: `%rdi` context is copied to `%r11` to free legacy byte-addressable registers for lookup indexing, which is a recurring x86_64 assembly pattern here. This file is the simplest reference point for understanding the algorithm before reading vectorized variants.

## `sources/bpf-next/arch/x86/crypto/twofish.h`
Purpose: header for Twofish assembly entry points shared across scalar, 3-way, and AVX glue.

Important symbols/configuration: declares `twofish_enc_blk`, `twofish_dec_blk`, `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, and external `twofish_dec_blk_cbc_3way`. Includes `crypto/b128ops.h` and `crypto/twofish.h`.

Dependencies/integration: used by [twofish_avx_glue.c] and [twofish_glue_3way.c]. Encodes the split between scalar block ABI and special 3-way helpers.

Risks/study notes: `twofish_dec_blk_cbc_3way` is declared but implemented in C, not assembly, so mode-specific helpers are not uniformly low-level.

## `sources/bpf-next/arch/x86/crypto/twofish_avx_glue.c`
Purpose: registers AVX-based Twofish ECB/CBC skcipher implementations, combining 8-way AVX, 3-way parallel, and scalar paths.

Important symbols/configuration: `TWOFISH_PARALLEL_BLOCKS=8`; ECB decrypt/encrypt tiers are 8-way AVX, 3-way x86_64 helper, then scalar; CBC decrypt similarly uses `twofish_cbc_dec_8way`, then `twofish_dec_blk_cbc_3way`, then scalar. Priority is 400.

Dependencies/integration: uses [twofish.h] and [ecb_cbc_helpers.h]. Feature gating is SSE/YMM xstate only.

Risks/study notes: this glue is more heterogeneous than the Serpent/Cast files because its leftover path is a dedicated 3-block implementation rather than only scalar. Study CBC decrypt across this file plus [twofish_glue_3way.c] to see how chaining responsibilities are split.

## `sources/bpf-next/arch/x86/crypto/twofish_glue.c`
Purpose: registers the base scalar `twofish-asm` block cipher as a legacy `crypto_alg` cipher, not a skcipher mode wrapper.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`; wraps them in `twofish_encrypt/decrypt`; registers a single `crypto_alg` named `"twofish"`/driver `"twofish-asm"` at priority 200 with `CRYPTO_ALG_TYPE_CIPHER`.

Dependencies/integration: depends on scalar assembly and `twofish_setkey`. This is the base algorithm provider that higher-level mode wrappers can build on elsewhere.

Risks/study notes: unlike the other glue files in this subset, this uses the older cipher API (`crypto_tfm`) instead of `crypto_skcipher`. That makes it useful as an API-era contrast point.

## `sources/bpf-next/arch/x86/crypto/twofish_glue_3way.c`
Purpose: registers 3-way parallel Twofish ECB/CBC skcipher implementations and exports the 3-way helpers.

Important symbols/configuration: exports `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, and `twofish_dec_blk_cbc_3way`; priority 300. `twofish_dec_blk_cbc_3way()` handles in-place CBC decrypt by buffering two ciphertext blocks, decrypting three blocks, and XORing blocks 2-3 with previous ciphertext. `is_blacklisted_cpu()` disables the module on Intel Bonnell/Saltwell Atom and Pentium 4 unless `force` is set.

Dependencies/integration: depends on [twofish.h] and [ecb_cbc_helpers.h]. AVX Twofish glue reuses `twofish_dec_blk_cbc_3way` for leftovers.

Risks/study notes: the CPU blacklist is performance-motivated, not correctness-motivated, and is unusual among these crypto modules. `ECB_WALK_START(..., -1)` means no FPU gating here because the code is plain GPR assembly.

## `sources/bpf-next/arch/x86/entry/Makefile`
Purpose: build rules for x86 low-level entry code.

Important symbols/configuration: disables KASAN/UBSAN/KCOV; removes ftrace flags from `syscall_32.o`/`syscall_64.o`; adds `-fno-stack-protector` to syscall objects and `entry_fred.o`; selects objects by `$(BITS)`, `CONFIG_X86_FRED`, `CONFIG_IA32_EMULATION`, and `CONFIG_PREEMPTION`.

Dependencies/integration: drives compilation of [entry.S], [entry_32.S], generated `entry_$(BITS).o`/`syscall_$(BITS).o`, and subdirs `vdso/` and `vsyscall/`.

Risks/study notes: the explicit sanitizer/ftrace/stack-protector settings are part of the ABI and reliability story for entry code, not mere performance tweaks.

## `sources/bpf-next/arch/x86/entry/calling.h`
Purpose: shared assembly macro header defining x86 calling conventions, register save/restore helpers, CR3/PTI switching, IBRS/swapgs mitigations, per-CPU base loading, and thunk generators.

Important symbols/configuration: on x86_64 it defines `PUSH_REGS`, `CLEAR_REGS`, `POP_REGS`, PTI helpers (`SWITCH_TO_KERNEL_CR3`, `SWITCH_TO_USER_CR3*`, `PARANOID_RESTORE_CR3`), mitigation helpers (`IBRS_ENTER/EXIT`, `FENCE_SWAPGS_*`), and per-CPU GSBASE helpers. It also contains 32-bit variants for `THUNK` and common `STACKLEAK_ERASE`/`GET_PERCPU_BASE` logic.

Dependencies/integration: included by [entry.S] and [entry_32.S]; relies on many asm headers for unwind hints, MSRs, speculation mitigations, percpu offsets, and CPUID feature alternatives.

Risks/study notes: this is policy-heavy infrastructure, not just convenience macros. Many macros compile to nothing depending on config bits, so reasoning about actual code requires following `CONFIG_*` and `ALTERNATIVE` conditions.

## `sources/bpf-next/arch/x86/entry/entry.S`
Purpose: shared low-level entry support for both 32-bit and 64-bit x86, mainly mitigation helpers and exported entry-related symbols.

Important symbols/configuration: defines `write_ibpb`, `__WARN_trap`, the disguised `x86_verw_sel` operand in `.entry.text`, and emits `warn_thunk_thunk` via `THUNK`. It also exports `__ref_stack_chk_guard` under stack protector + SMP conditions to work around Clang TLS stack cookie codegen issues.

Dependencies/integration: includes [calling.h] and numerous asm headers for speculation mitigations and unwind support. `write_ibpb` and `x86_verw_sel` are exported for KVM use.

Risks/study notes: this file is small but security-sensitive; each symbol exists to preserve correct behavior across mitigation, unwinding, and toolchain edge cases. The section placement (`.noinstr.text`, `.entry.text`) is operationally significant.

## `sources/bpf-next/arch/x86/entry/entry_32.S`
Purpose: main 32-bit x86 entry/exception/syscall assembly, including INT80, SYSENTER, NMI, exception dispatch, stack switching, PTI handling, and context-switch assembly.

Important symbols/configuration: major entry points include `entry_SYSENTER_32`, `entry_INT80_32`, `asm_exc_nmi`, `asm_exc_double_fault`, `__switch_to_asm`, and `ret_from_fork_asm`. The file defines extensive macros for CR3 switching, frame fixups, save/restore sequences, ESPFIX handling, kernel-entry-stack to task-stack migration, exception stub generation, and paranoid exit paths. `handle_exception` is the central common exception path.

Dependencies/integration: depends heavily on [calling.h], per-CPU/TSS layout, alternative patching, PTI configuration, and kernel C handlers such as `do_SYSENTER_32`, `do_int80_syscall_32`, `exc_nmi`, `doublefault_shim`, `__switch_to`, and `ret_from_fork`.

Risks/study notes: this is the highest-risk file in the subset: control-flow, privilege transitions, CR3 state, stack selection, and mitigation ordering all interact. The comments are unusually rich and are part of the implementation contract; for study, track one path at a time: SYSENTER fastpath, INT80 return path, NMI on entry stack, and kernel-stack/entry-stack switching.
