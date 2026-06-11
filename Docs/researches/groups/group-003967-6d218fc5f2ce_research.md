## `sources/bpf-next/lib/crypto/x86/poly1305-x86_64-cryptogams.pl`
- Perl code generator for x86_64 Poly1305 assembly; emits scalar, AVX, AVX2, AVX512, and VPMADD52/base-2^44 paths plus Win64 SEH metadata and non-kernel ChaCha20-Poly1305 XOR helpers.
- Key generated entrypoints are `poly1305_init_x86_64`, `poly1305_blocks_x86_64`, `poly1305_emit_x86_64`, `poly1305_blocks_avx`, `poly1305_blocks_avx2`, `poly1305_blocks_avx512`, `poly1305_emit_avx`, `poly1305_blocks_vpmadd52`, and `poly1305_emit_base2_44`; `poly1305_iteration` is the scalar multiply/reduce core reused by helper stubs.
- Configuration is driven by `$flavour`, `$output`, `$kernel`, `$win64`, and detected assembler/compiler AVX capability; non-kernel builds probe toolchain versions and route through `x86_64-xlate.pl`, while kernel builds assume full feature availability and rely on C-side dispatch.
- Integration points visible here are the exact context layouts for base-2^64, base-2^26, and base-2^44 states, and the runtime dispatch hooks written by `poly1305_init_x86_64` into caller-provided function pointers in non-kernel mode.
- Main risks are layout/ABI fragility, multiple radix representations that must stay synchronized with C wrappers, and very high maintenance cost: correctness depends on carry propagation, hand-written reductions, OS-specific unwind data, and exact CPU feature gating.

## `sources/bpf-next/lib/crypto/x86/poly1305.h`
- Kernel-side wrapper/header for x86 Poly1305; defines `struct poly1305_arch_internal`, bridges scalar and SIMD backends, and performs runtime dispatch with static keys.
- The overlaid `h[5]/is_base2_26` and `hs[3]` fields mirror the assembly’s dual radix layouts; `rn[9]` matches the AVX precomputed key-power table produced by the generator.
- `convert_to_base2_64()` is the critical safety shim for mixed-context use: it fully reduces a base-2^26 accumulator back into the scalar base-2^64 form, then clears `is_base2_26`.
- `poly1305_blocks()` gates SIMD on `poly1305_use_avx*`, `irq_fpu_usable()`, and a short-message threshold of 18 blocks (288 bytes); it processes at most one page per `kernel_fpu_begin()/end()` pair to limit preemption-off time.
- Risks/study notes: the comment explicitly documents cross-context misuse as a supported fallback; correctness here depends on exact struct layout agreement with the assembly file and on emitting via `poly1305_emit_avx()` whenever AVX mode may have left the state in base-2^26.

## `sources/bpf-next/lib/crypto/x86/polyval-pclmul-avx.S`
- AVX/PCLMULQDQ implementation of POLYVAL that hashes up to 8 blocks per stride using precomputed key powers and a two-step “polynomial multiply then Montgomery reduction” strategy.
- Important macros are `schoolbook1_iteration`/`schoolbook1_noload` for carryless partial products, `schoolbook2` for assembling the 256-bit polynomial from `LO/MI/HI`, `montgomery_reduction` for reduction mod `x^128 + x^127 + x^126 + x^121 + 1`, and `full_stride`/`partial_stride` for 8-block and tail processing.
- Exposed functions are `polyval_mul_pclmul_avx()` for single multiplication and `polyval_blocks_pclmul_avx()` for block evaluation; both depend on `.Lgstar` and the implicit x86_64 SysV register ABI.
- Integration role is low-level backend only: caller must provide the accumulator, precomputed key powers `h^8 ... h^1`, and complete block counts; this file does no feature probing or FPU wrapping itself.
- Risks are mostly algebraic and ABI-related: the Montgomery-form reasoning is nontrivial, partial-stride logic rewinds `KEY_POWERS` based on residual block count, and any change in key-power layout or block ordering would silently break correctness.

## `sources/bpf-next/lib/crypto/x86/sha1-avx2-asm.S`
- AVX2 SHA-1 transform optimized for x86_64, processing multiple blocks with a two-block software pipeline and vectorized message-schedule precomputation.
- Core structure is macro-driven: `PRECALC_*` build `W+K` values into a stack workspace, `RR` executes two rounds at a time while switching Boolean functions across the 80-round schedule, and `SHA1_PIPELINED_MAIN_BODY` overlaps hashing of one block with schedule generation for later blocks.
- The generated public symbol is `sha1_transform_avx2`; it requires AVX2 plus BMI1/BMI2-style instructions such as `rorx`, and uses a large aligned stack buffer (`W_SIZE`) plus `vzeroupper`.
- Integration role is pure transform backend for `sha1.h`; it assumes the caller already handled FPU state and CPU feature selection, and it updates `struct sha1_block_state` in place.
- Risks/study notes: this is highly register-renamed code with circular buffer math in `WK()`/`PRECALC_WK()`, so off-by-one errors are hard to audit; the block pipeline also means small-block behavior is intentionally delegated to higher-level selection logic.

## `sources/bpf-next/lib/crypto/x86/sha1-ni-asm.S`
- SHA-1 backend using Intel SHA extensions; much smaller than the AVX/SSSE3 paths because the round function and schedule updates are offloaded to `sha1rnds4`, `sha1msg1`, `sha1msg2`, and `sha1nexte`.
- `do_4rounds` is the central macro: for each 4-round group it loads/swaps message words, advances the message schedule when applicable, and alternates between `E0`/`E1` while keeping `ABCD` in extension-friendly lane order.
- `sha1_ni_transform` loops over blocks, saves the incoming state for feed-forward addition, executes 80 rounds via five 16-round macro expansions, then restores output ordering before writing back.
- Dependencies are explicit: `PSHUFFLE_BYTE_FLIP_MASK` for endianness conversion, SysV x86_64 calling convention, and a caller that guarantees nonzero block count as noted in the comment.
- Main risks are state-packing subtlety and structure-layout assumptions; the code continuously shuffles between digest order and SHA-NI operand order, so any wrapper mismatch would corrupt the hash silently.

## `sources/bpf-next/lib/crypto/x86/sha1-ssse3-and-avx.S`
- Shared macro source that instantiates both `sha1_transform_ssse3` and `sha1_transform_avx`; the AVX variant is mostly the SSSE3 algorithm with VEX-encoded instructions and slightly different scheduling macros.
- Important pieces are `SHA1_VECTOR_ASM`, `SHA1_PIPELINED_MAIN_BODY`, `RR`, and the `W_PRECALC_*` families; message scheduling uses a 64-entry circular buffer on the stack and swaps in different vector primitives via macro redefinition.
- The SSSE3 half uses `pshufb`/`palignr`; the AVX half redefines the same scheduler with `vpshufb`, `vpalignr`, `vpaddd`, `vpxor`, and `vmovdqu`, then reuses the exact same scalar round body.
- Integration role is backend selection target for `sha1.h`; it does no feature detection, only provides the optimized transforms once wrappers have entered FPU context.
- Risks/study notes: this file relies on macro mutation (`.purgem`, redefining `xmm_mov`, scheduler macros) rather than duplicated functions, which keeps logic aligned but makes auditing harder because SSSE3 and AVX semantics are intertwined in one source.

## `sources/bpf-next/lib/crypto/x86/sha1.h`
- Architecture dispatch layer for SHA-1 on x86_64; installs a `static_call` target and wraps asm transforms in FPU-safe C helpers.
- `DEFINE_X86_SHA1_FN` generates wrappers for SSSE3, AVX, and SHA-NI backends; `sha1_blocks_avx2()` adds a small policy layer that falls back to AVX when fewer than `SHA1_AVX2_BLOCK_OPTSIZE` blocks are present.
- `sha1_blocks()` is the single call site used by generic code, while `sha1_mod_init_arch()` selects the fastest available backend in descending priority: SHA-NI, AVX2+BMI1+BMI2, AVX, then SSSE3.
- Dependencies are CPU feature predicates (`boot_cpu_has`, `cpu_has_xfeatures`), `irq_fpu_usable()`, and `kernel_fpu_begin/end`; the asm files themselves are decoupled from those kernel concerns.
- Risks are mostly selection-policy related: small-block AVX2 avoidance is heuristic, and the wrapper correctness depends on every asm backend preserving the generic state layout exactly.

## `sources/bpf-next/lib/crypto/x86/sha256-avx-asm.S`
- AVX1 SHA-256 transform that processes one message block at a time while vectorizing the message schedule in 4-word chunks.
- `FOUR_ROUNDS_AND_SCHED` fuses four scalar rounds with computation of `s0`, `s1`, and the next `W` words using `vpalignr`, `vpsrld`, `vpslld`, `vpshufb`, and shuffle masks `_SHUF_00BA` / `_SHUF_DC00`; `DO_ROUND` handles the last 16 rounds after scheduling is complete.
- Public entrypoint is `sha256_transform_avx`; it loads initial state words into GPRs, stores `W+K` vectors on the stack, iterates over all 64 rounds, and feeds the result back into the context.
- Integration role is straightforward backend use from `sha256.h`; the caller owns CPU/FPU gating, while this file owns only compression of complete blocks.
- Risks/study notes: the mixed scalar/vector design is dense and register-heavy, uses symbolic register rotation macros extensively, and depends on stack-resident transfer buffers `_XFER` matching round ordering exactly.

## `sources/bpf-next/lib/crypto/x86/sha256-avx2-asm.S`
- AVX2/BMI2 SHA-256 backend that schedules and hashes two blocks at a time; it also contains a special last-block/single-block path so odd block counts are handled without a separate function.
- `FOUR_ROUNDS_AND_SCHED` is the dual-block analog of the AVX version, operating on `ymm` vectors and storing per-round `W+K` data for both blocks into `_XFER`; `DO_4ROUNDS` replays those scheduled values during the second-block or tail phase.
- Main entrypoint `sha256_transform_rorx` uses `rorx`, `vperm2i128`, `vpshufb`, and `vzeroupper`; it transposes two 64-byte blocks into lane-friendly form, hashes the first block while scheduling both, then reuses the schedule for the second.
- Integration role is the AVX2 path selected by `sha256.h` when AVX2 and BMI2 are present; the wrapper names it as the “avx2” implementation even though the symbol is `sha256_transform_rorx`.
- Risks are tail-path complexity and ABI sensitivity: the function has separate one-block, paired-block, and final-block flows, and correctness depends on subtle `INP_END` comparisons and exact `_XFER` stack indexing.

## `sources/bpf-next/lib/crypto/x86/sha256-ni-asm.S`
- Intel SHA extension backend for SHA-256, with both a normal block transform (`sha256_ni_transform`) and a specialized dual-message finalization helper (`sha256_ni_finup2x`).
- `do_4rounds` drives the block transform using `sha256rnds2`, `sha256msg1`, and `sha256msg2`, while carefully repacking state between memory order (`DCBA`/`HGFE`) and the extension-friendly split form (`ABEF`/`CDGH`).
- `sha256_ni_finup2x` is more unusual: it hashes two equal-length messages in parallel from a shared initial context, handling buffered bytes, padding, optional extra count-only block, and final digest byte-swapping entirely in assembly.
- Dependencies include the constant table `K256`, `PSHUFFLE_BYTE_FLIP_MASK`, and exact `struct __sha256_ctx` field offsets assumed by the finup helper; those offsets are asserted in `sha256.h`.
- Risks/study notes: `finup2x` is performance-specialized but structurally brittle because it mixes context-buffer state, two message streams, and final padding state machine logic in one routine.

## `sources/bpf-next/lib/crypto/x86/sha256-ssse3-asm.S`
- SSSE3 SHA-256 backend, conceptually parallel to the AVX version but using SSE/SSSE3 instructions only and processing one block at a time.
- `FOUR_ROUNDS_AND_SCHED` computes four rounds plus message-schedule updates with `palignr`, `pshufb`, `pslld`, `psrld`, and lane-shuffle masks; `DO_ROUND` finishes the trailing rounds once scheduling is complete.
- The public symbol is `sha256_transform_ssse3`; it keeps the current digest in GPRs, stores `W+K` on the stack, and iterates over message blocks until `INP_END`.
- Integration role is the fallback SIMD backend for `sha256.h` when AVX-class features are unavailable but SSSE3 exists.
- Risks are similar to the AVX file: dense scalar/vector interleaving, manual rotation macros, and hidden coupling between shuffle masks, schedule ordering, and stack buffer layout.

## `sources/bpf-next/lib/crypto/x86/sha256.h`
- x86_64 SHA-256 dispatch/wrapper layer; defines `sha256_blocks()` as a `static_call`, chooses among SSSE3/AVX/AVX2/SHA-NI/PHE backends, and exposes an optimized two-message finalization hook.
- `DEFINE_X86_SHA256_FN` wraps asm transforms with `irq_fpu_usable()` and `kernel_fpu_begin/end`; `sha256_blocks_phe()` is a distinct vendor path using Zhaoxin `REP XSHA256` and a required 16-byte-aligned temporary buffer.
- `sha256_finup_2x_arch()` exposes `sha256_ni_finup2x()` only when SHA-NI is enabled, `len` is between one block and 65536 bytes, and FPU use is allowed; it also `kmsan_unpoison_memory()`s both outputs.
- Static assertions on `struct __sha256_ctx` offsets are essential integration glue for the assembly finup helper, since that routine directly addresses `state`, `bytecount`, and `buf`.
- Risks/study notes: dispatch priority is SHA-NI, then Zhaoxin PHE, then AVX2/BMI2, AVX, SSSE3; the PHE path has unusual alignment and vendor assumptions, while `finup_2x` is intentionally bounded to avoid long preemption-disabled windows.

## `sources/bpf-next/lib/crypto/x86/sha512-avx-asm.S`
- AVX SHA-512 compression function for x86_64; processes one 128-byte block at a time and schedules message words two 64-bit lanes at a time with AVX XMM instructions.
- Core macros are `SHA512_Round` for a single scalar round, `SHA512_2Sched_2Round_avx` for overlapping two rounds with generation of the next two `W` values, and `RotateState`/`RORQ` for register management and rotates.
- Public symbol `sha512_transform_avx` allocates stack for all 80 schedule words plus a tiny `WK` buffer, byte-swaps incoming qwords with `XMM_QWORD_BSWAP`, pre-adds `K512`, and updates the digest after each block.
- Dependencies visible here are only the SysV ABI and the large mergeable `K512` constant table; higher-level CPU/FPU selection is outside this snippet.
- Risks/study notes: the scheduler intentionally leads hashing by one iteration, which makes control flow harder to reason about; this file is also more scalar-heavy than the SHA-256 AVX code, so performance and correctness both hinge on the exact interleaving chosen.
