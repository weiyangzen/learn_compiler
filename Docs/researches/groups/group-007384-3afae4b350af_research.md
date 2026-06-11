## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_msvc.asm`

Purpose: hand-written Windows x64/MSVC AVX2 implementation of `blake3_hash_many_avx2`, optimized for hashing many equal-sized BLAKE3 inputs in parallel. It exports both `blake3_hash_many_avx2` and `_blake3_hash_many_avx2`, matching common MSVC/C symbol naming variants.

Important symbols and configuration:
- `_TEXT` contains one large entry point with a fast 8-way path (`outerloop8`/`innerloop8`) and tail handlers for 4, 2, and 1 remaining inputs (`final7blocks`, `final3blocks`, `final1blocks`).
- `_RDATA` defines SIMD constants: `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, and scalar `BLAKE3_IV`.
- The function preserves Win64 nonvolatile GPRs and XMM6-XMM15, aligns the stack to 64 bytes, and ends with `vzeroupper`, so it is ABI-aware and safe to call from mixed SSE/AVX code.
- Observed Win64 argument layout matches the BLAKE3 “hash many” API shape: register args hold `inputs`, `num_inputs`, `blocks`, `key`; stack args supply `counter`, `increment_counter`, `flags`, `flags_start`, `flags_end`, and `out`.

Dependencies and integration role:
- This file depends on external CPU-feature dispatch and on the exact BLAKE3 flag/counter semantics expected by higher-level code; there are no runtime CPUID checks here.
- The 8-way path broadcasts the key words, loads eight input pointers, transposes eight 64-byte message blocks into lane-major form on the stack, then runs a fully unrolled BLAKE3 compression schedule over AVX2 YMM registers.
- Counter handling is vectorized: `increment_counter` is turned into an all-ones/all-zeros mask, `ADD0`/`ADD1` create per-lane deltas, and `CMP_MSB_MASK` supports carry propagation into the high 32-bit counter words.
- Tail paths reuse the same algorithm at narrower widths, so one entry point covers all remaining input counts without scalar fallback until the final single-input path.

Risks:
- Extremely high maintenance risk: correctness depends on manual register allocation, stack-slot conventions, and long unrolled instruction sequences with no structural abstraction.
- ABI fragility is real: stack offsets such as `[rbp+68H]`, `[rbp+70H]`, and `[rbp+90H]` are tied to Win64 calling convention and the exact prologue layout.
- Portability is intentionally narrow: this is Windows/MSVC syntax and AVX2-specific; any build-system mismatch or missing feature gating would fail hard.
- Review/debug difficulty is high because message permutation, round structure, and output re-transposition are encoded as raw shuffle sequences rather than named helper macros.

Study notes:
- Read it in layers: prologue/argument setup, vectorized counter init, `outerloop8` load+transpose stage, repeated round schedule, output transpose/store, then 4/2/1 tail reductions.
- The most useful landmarks are the saved counter vectors at `[rsp+220H]/[rsp+240H]`, block-byte limit at `[rsp+2C0H]`, per-block flags staged through `[rsp+200H]`, and the final lane-to-output transposes before stores to `out`.

## `sources/mold/third-party/blake3/c/blake3_avx512.c`

Purpose: intrinsic-based BLAKE3 implementation for AVX-512-capable builds, covering single-block compression, multi-input hashing, and XOF expansion. Despite the filename, it spans three SIMD widths: 128-bit helpers for 4-way parallelism, 256-bit helpers for 8-way parallelism, and 512-bit helpers for 16-way parallelism.

Important symbols and configuration:
- Public entry points are `blake3_compress_xof_avx512`, `blake3_compress_in_place_avx512`, `blake3_hash_many_avx512`, and `blake3_xof_many_avx512`.
- Core helper families are width-specialized: `loadu_*`, `storeu_*`, `add_*`, `xor_*`, `set1_*`, and `rot{16,12,8,7}_*`.
- `compress_pre` is a fully unrolled 7-round single-input compressor using `g1`, `g2`, `diagonalize`, and `undiagonalize`; it relies on `IV`, `counter_low`, `counter_high`, and `BLAKE3_BLOCK_LEN` from `blake3_impl.h`.
- `round_fn4`, `round_fn8`, and `round_fn16` implement the 7 BLAKE3 rounds using `MSG_SCHEDULE[r]`, with matching transpose helpers (`transpose_vecs_128/256/512`, `transpose_msg_vecs4/8/16`) to convert between input-major memory layout and lane-major SIMD state.
- `load_counters4/8/16` build per-lane counters. The 16-way version contains an explicit workaround for a broken GCC 5.4 AVX-512 compare intrinsic.

Dependencies and integration role:
- Depends on `blake3_impl.h` for constants, schedule tables, `load_block_words`, and small utilities, plus `<immintrin.h>` for ISA intrinsics.
- `blake3_hash_many_avx512` is the batch dispatcher: process groups of 16, then 8, then 4, then scalar `hash_one_avx512` for leftovers; it also advances the base counter only when `increment_counter` is true.
- `blake3_xof_many_avx512` follows the same 16/8/4/1 batching pattern for extendable-output blocks.
- The 16-way hash path pads eight live state vectors with zeros before `transpose_vecs_512`, then stores only the lower 256-bit halves with masked stores; that is a deliberate packing strategy, not dead code.

Risks:
- Compiler/ISA sensitivity is high: this code assumes support for AVX-512 plus rotation intrinsics like `_mm512_ror_epi32`, and it mixes SSE/AVX2/AVX-512 idioms in one translation unit.
- The `storeu_256` and `storeu_512` signatures declare `dest[16]` even though they write 32 and 64 bytes respectively. It works because array parameters decay to pointers, but the type is misleading and easy to misuse.
- Correctness depends on nontrivial transpose logic and per-width counter generation; these are dense, subtle, and likely bug-prone if edited casually.
- There is no local runtime feature check, so integration must ensure this object is only called after CPU dispatch selects the AVX-512 backend.

Study notes:
- The file is easiest to understand as four layers: scalar-width helper wrappers, single-input compression (`compress_pre`), parallel round functions plus transposes (`round_fn*`, `transpose_*`), then top-level batch dispatchers.
- `compress_pre` manually encodes message permutations round by round, while `round_fn4/8/16` use `MSG_SCHEDULE`; that split is intentional and worth noting during review.
- The 4/8/16 implementations are structurally parallel. Once one transpose path makes sense, the others mostly scale the same idea across wider vectors.
