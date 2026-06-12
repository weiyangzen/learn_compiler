# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx512_x86-64_windows_msvc.asm

## Purpose
`blake3_avx512_x86-64_windows_msvc.asm` is the Windows MSVC x86-64 AVX-512 assembly backend for BLAKE3. It provides the highest-throughput x86 implementation in this work item: a 16-way batched `hash_many` kernel plus AVX-512 implementations of single-block compression and XOF output generation. The file is specialized to the Windows calling convention and `ml64` assembler syntax.

## Important APIs/data structures
- Exported symbols:
  - `blake3_hash_many_avx512` / `_blake3_hash_many_avx512`
  - `blake3_compress_in_place_avx512` / `_blake3_compress_in_place_avx512`
  - `blake3_compress_xof_avx512` / `_blake3_compress_xof_avx512`
- Main constant tables in `_RDATA`:
  - `INDEX0`, `INDEX1` for lane permutation during 16-way transposition
  - `ADD0`, `ADD1`, `ADD16` for counter generation and advancement
  - `BLAKE3_BLOCK_LEN`
  - `BLAKE3_IV`, `BLAKE3_IV_0..3`
- Key control labels:
  - `outerloop16`, `innerloop16`
  - `final15blocks`, `final7blocks`, `final3blocks`, `final1block`
  - `innerloop8`, `innerloop4`, `innerloop2`, `innerloop1`
  - `roundloop4`, `roundloop2`, `roundloop1`
  - `unwind`

## Control flow
- `blake3_hash_many_avx512` saves Windows callee-saved vector registers, aligns the stack, and builds low/high counter vectors using AVX-512 mask registers.
- The main fast path is `outerloop16`:
  - Broadcast key words into `zmm0..zmm7`.
  - Load sixteen input pointers.
  - In each block iteration, gather/transposes sixteen message streams into lane-major vectors using `vpunpck*`, `vshufps`, and `vpermt2d` with `INDEX0/INDEX1`.
  - Execute the BLAKE3 round function across sixteen lanes with AVX-512 integer add/xor/rotate/shuffle instructions.
  - Store sixteen 32-byte outputs and advance counters using `ADD16`.
- If fewer than sixteen inputs remain, the file does not call into another backend. Instead it enters staged tail paths:
  - `final15blocks` handles an 8-way batch.
  - `final7blocks` handles a 4-way batch.
  - Additional labels handle 2-way and 1-way leftovers.
- `blake3_compress_in_place_avx512` and `blake3_compress_xof_avx512` are narrower 128-bit-state routines, still using AVX-512-era rotate/blend instructions for the seven-round compression loop.
- All exits funnel through `unwind` or restore blocks that reload saved XMM registers and perform `vzeroupper`.

## Dependencies
- Windows x86-64 calling convention and `ml64` syntax (`PROC`, `ENDP`, segment directives).
- AVX-512 instruction availability, especially masked operations, `vpermt2d`, and wide integer rotates.
- `blake3_dispatch.c` must gate calls on both `AVX512F` and `AVX512VL` (and Windows excludes `xof_many` elsewhere).
- Symbol declarations in `blake3_impl.h` define the ABI this file must satisfy.

## Integration points
- `blake3_dispatch.c` uses this file for:
  - `blake3_hash_many_avx512` when both `AVX512F` and `AVX512VL` are available.
  - `blake3_compress_in_place_avx512` and `blake3_compress_xof_avx512` when `AVX512VL` is available.
- `blake3_xof_many_avx512` is not exported here, which matches the dispatch-layer restriction that AVX-512 XOF-many assembly is only used on non-Windows builds.
- The counter and lane-layout logic in this file sets the practical upper bound reflected by `blake3_simd_degree() == 16`.

## Risks
- This is highly specialized code: Windows-only, AVX-512-only, and assembler-specific. Portability is intentionally narrow.
- The file contains multiple tail kernels instead of one shared fallback path, so correctness must be maintained separately for 16-, 8-, 4-, 2-, and 1-way cases.
- Comments note at least one assembler limitation (`ml64.exe` not understanding a preferred syntax form), which means source maintainability is constrained by toolchain quirks.
- Any mismatch between dispatch gating and the actual instruction set required here would cause illegal-instruction faults rather than soft fallback.

## Test/build signals
- Saved/restored XMM6-XMM15 and explicit stack-frame management are direct signals that the implementation is written for the Windows ABI, not merely generic x86-64 assembly.
- The absence of a Windows `xof_many` export aligns with the dispatch-layer comment about the current assembly implementation, which is an integration-level test signal.
- Multiple explicit tail kernels imply validation should cover non-multiple-of-16 batch sizes, not just the peak-throughput case.
- The embedded comment about `ml64.exe` syntax limitations is a build signal that this file has been adapted to specific assembler behavior rather than relying on ideal syntax support.
