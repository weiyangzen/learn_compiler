## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_gnu.S`
Purpose: GNU-style x86-64 Windows assembly backend for BLAKE3 SSE2, exporting `blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, and `blake3_compress_xof_sse2` with both plain and leading-underscore names. It implements the Windows ABI directly, including saving nonvolatile GPRs and XMM6-XMM15.

Important symbols/configuration:
- `blake3_hash_many_sse2`: main 4-way parallel hash path plus 2-way and 1-way tail handlers.
- `blake3_compress_in_place_sse2`: single-block CV update.
- `blake3_compress_xof_sse2`: single-block XOF output path writing 64 output bytes.
- Read-only tables: `BLAKE3_IV*`, `BLAKE3_BLOCK_LEN`, `ADD0`, `ADD1`, `CMP_MSB_MASK`, and `PBLENDW_*` masks used to emulate SSE4.1-style lane blending with SSE2 instructions.

Dependencies:
- Includes `llvm_blake3_prefix.h`, presumably for symbol prefixing/namespace control.
- Depends on Windows x64 register/stack argument layout; stack slots like `[rbp+0x68]`, `[rbp+0x70]`, etc. are ABI-sensitive.
- Depends on SSE2 integer/vector ops only; no SSE4.1 instructions appear.

Integration role:
- High-performance Windows/GNU codegen target for BLAKE3 when SSE2 is available.
- `hash_many` processes four inputs in parallel, transposes message lanes into SIMD form, runs seven unrolled rounds, then de-transposes output.
- Tail code handles remaining 2 or 1 inputs without calling out to C.

Risks:
- Extremely duplicated, fully unrolled code is hard to audit and keep in sync with higher-level implementations.
- Counter increment/carry handling (`ADD0/ADD1` plus `CMP_MSB_MASK`) is subtle and easy to break.
- Tail paths use different packing logic from the 4-way path; regressions can hide there.
- Manual preservation/restoration of Windows nonvolatile XMM registers is correctness-critical.

Study notes:
- The assembly maps directly onto BLAKE3’s 7-round compression structure: add/xor/rotate steps appear as `paddd`, `pxor`, and shift/or sequences for rotates.
- The 4-way path stores transposed message words on the stack at `[rsp+0x00..0xF0]`.
- SSE2 lacks `pshufb`/`pblendw`, so byte rotations are synthesized with shuffle/shift logic and blend masks.

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_msvc.asm`
Purpose: MASM/MSVC assembly variant of the same Windows SSE2 backend. It provides `llvm_blake3_hash_many_sse2`, `llvm_blake3_compress_in_place_sse2`, and `llvm_blake3_compress_xof_sse2`, plus underscore aliases.

Important symbols/configuration:
- Public entry points mirror the GNU file semantically.
- Labels like `outerloop4`, `innerloop4`, `final3blocks`, `innerloop2`, `innerloop1` make the 4-way, 2-way, and 1-way structure more explicit than the GNU syntax file.
- Constant tables in `_RDATA` match the GNU variant: IV vectors, counter-add vectors, carry mask, and pseudo-blend masks.

Dependencies:
- MASM syntax and PE/COFF section conventions (`_TEXT`, `_RDATA`).
- Same Windows x64 ABI assumptions as the GNU version.
- Uses only SSE2-era instructions; pseudo-blending is done via `pand`/`por` with masks.

Integration role:
- Functionally the same optimized backend as the GNU file, but for MSVC/MASM-based builds.
- Likely exists to avoid assembler portability problems while keeping one algorithmic implementation per platform/toolchain family.

Risks:
- This file duplicates almost all logic from the GNU Windows assembly file; divergence between the two is a maintenance hazard.
- Constant definitions must stay bit-identical across variants.
- ABI bugs here would be toolchain-specific and hard to catch if only one Windows assembler path is routinely tested.

Study notes:
- The naming is clearer than the GNU file: `outerloop4` hashes four inputs, `final3blocks` handles leftovers.
- The code structure is a near textual port of the GNU assembly, useful for cross-checking semantics.
- `CMP_MSB_MASK` is declared as `dd 8 dup(80000000H)` here, reflecting MASM formatting rather than a conceptual difference.

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41.c`
Purpose: SSE4.1 intrinsic implementation of BLAKE3 compression and multi-input hashing. This is a readable, portable SIMD backend that also serves as a strong reference for the hand-written assembly variants.

Important symbols/configuration:
- `DEGREE 4`: the SIMD width for `hash_many`.
- Small helpers: `loadu`, `storeu`, `addv`, `xorv`, `set1`, `set4`, `rot16`, `rot12`, `rot8`, `rot7`.
- Core mixing helpers: `g1`, `g2`, `diagonalize`, `undiagonalize`.
- `compress_pre`: builds the four working rows and executes the 7-round single-block compression schedule.
- Public API: `blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`, `blake3_hash_many_sse41`.
- Parallel helpers: `round_fn`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`, `blake3_hash4_sse41`, `hash_one_sse41`.

Dependencies:
- `blake3_impl.h` for `IV`, `MSG_SCHEDULE`, `BLAKE3_*` sizes, `counter_low/high`, and `INLINE`.
- `<immintrin.h>` for SSE4.1 intrinsics such as `_mm_shuffle_epi8`, `_mm_blend_epi16`, and `_mm_insert`-style behavior via intrinsics.
- `memcpy` is used for CV/key copying in `hash_one_sse41`.

Integration role:
- Provides the SSE4.1 backend used for both single compression and batched hashing.
- `blake3_hash_many_sse41` hashes in groups of four and falls back to scalar-with-SIMD-compress for leftovers.
- `blake3_hash4_sse41` keeps four chaining values in transposed SIMD lanes and updates counters vectorially.

Risks:
- Correctness depends on exact agreement between intrinsic shuffle/blend patterns and the BLAKE3 message schedule.
- `load_counters` uses signed compare tricks for 64-bit carry propagation across 32-bit SIMD lanes; this is compact but non-obvious.
- `compress_pre` and `round_fn` encode the 7-round schedule differently; keeping them consistent matters.
- The implementation assumes SSE4.1 availability, especially for byte-shuffle and blend-heavy rotations/permutations.

Study notes:
- `compress_pre` is the best entry point for understanding the assembly files: the rounds are laid out explicitly and use the same state-machine structure.
- `round_fn` is the 4-way “message-schedule indexed” form used by `hash_many`; `compress_pre` is the single-block form.
- `transpose_msg_vecs` and `transpose_vecs` are the key to turning four independent byte streams into lane-parallel message words.

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_unix.S`
Purpose: Unix x86-64 assembly backend for the SSE4.1 implementation, exporting hidden/global symbols for `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`. It targets SysV-style platforms, with Apple/ELF section handling and optional CET support.

Important symbols/configuration:
- CET/visibility glue: `_CET_ENDBR`, `HIDDEN`, `.note.GNU-stack`, Apple vs ELF section directives.
- `blake3_hash_many_sse41`: 4-way hash path with 2-way and 1-way tails.
- `blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`: single-block primitives.
- Tables: `BLAKE3_IV`, `ROT16`, `ROT8`, `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `CMP_MSB_MASK`.

Dependencies:
- Includes `llvm_blake3_prefix.h`.
- Relies on SysV x86-64 calling convention: arguments arrive in registers, with later ones spilled at `[rbp+offset]`.
- Requires SSE4.1 features: `pshufb`, `pinsrd`, `pblendw`, `blendvps`.

Integration role:
- Unix assembly acceleration counterpart to the SSE4.1 C implementation.
- `hash_many` closely mirrors `blake3_hash4_sse41` plus inline tail handling, but in fully unrolled assembly.
- Uses `ROT16`/`ROT8` tables with `pshufb`, making rotations cheaper and closer to the intrinsic C backend than the SSE2 assembly is.

Risks:
- The Unix ABI path differs materially from Windows; argument packing and preserved-register expectations are platform-sensitive.
- The tail handling mixes `pinsrd`, `pblendw`, and `blendvps`; small lane-order mistakes would be hard to detect by inspection.
- Visibility/CET/macOS conditional assembly adds build-system sensitivity beyond pure algorithmic correctness.

Study notes:
- Compared with the SSE2 assembly, this file is much closer to the SSE4.1 C logic because it can use `pshufb` and `pblendw` directly.
- `ROT16` and `ROT8` are the byte-permutation masks corresponding to `rot16` and `rot8` in the C file.
- The 4-way path maintains low/high counter vectors in stack slots `[rsp+0x110]` and `[rsp+0x120]`, analogous to `load_counters` in the C backend.
