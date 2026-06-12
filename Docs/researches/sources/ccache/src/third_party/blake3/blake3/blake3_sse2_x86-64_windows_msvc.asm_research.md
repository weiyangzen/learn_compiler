# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse2_x86-64_windows_msvc.asm

## Purpose
This file implements the Windows x86-64 SSE2 BLAKE3 backend in MASM syntax for MSVC-style toolchains. It exposes the same three runtime entry points as the GNU Windows assembly file, covering multi-input hashing, in-place compression, and XOF compression, but adapts syntax, section declarations, and symbol handling to the Microsoft assembler ecosystem.

## Important APIs and Data Structures
The public interface is `blake3_hash_many_sse2`, `_blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, `_blake3_compress_in_place_sse2`, `blake3_compress_xof_sse2`, and `_blake3_compress_xof_sse2`. The main routine uses labeled regions `outerloop4`, `innerloop4`, `final3blocks`, `innerloop2`, `roundloop2`, `final1block`, `innerloop1`, and `roundloop1` to distinguish four-lane, two-lane, and one-lane execution. Constants live in `_RDATA` and include the IV, vectorized IV splats, block length, the signed-compare carry mask, and four blend-emulation masks.

Like the GNU version, this file does not define C structs. State is distributed across XMM registers, while the stack frame caches saved nonvolatile XMM registers, temporary message vectors, and counter/flag fragments for the tail paths. The output format is implicit in the stores: 32 bytes per chaining value for hash-many and compress-in-place, 64 bytes for XOF.

## Control Flow
`blake3_hash_many_sse2` begins with a full Windows x64 prologue, stack alignment, and XMM register saves. It computes per-lane counters from the scalar counter and an `increment_counter` flag, then enters `outerloop4` when at least four inputs are available. Each `innerloop4` iteration loads four pointers, transposes their 64-byte blocks into four SIMD lanes, runs the seven-round BLAKE3 mixing schedule, and updates the four outputs. After each completed input group it advances the input pointer array by 32 bytes, the output cursor by 128 bytes, and decrements the remaining count by four.

The tail logic is explicit. `final3blocks` checks whether two inputs remain and, if so, executes a two-lane compression loop with duplicated state registers for the pair. `final1block` handles a single remaining input with a scalarized two-register chaining value path. `unwind` restores the saved XMM and general registers and returns. The helper procedures `blake3_compress_in_place_sse2` and `blake3_compress_xof_sse2` each run a single seven-round compression sequence over one 64-byte block, differing only in whether they write back a 32-byte chaining value or a 64-byte XOF block.

## Dependencies
The implementation depends on MASM syntax features such as `PROC`, `ENDP`, segment declarations, and hexadecimal literals with `H` suffixes. It assumes Windows x64 register usage and stack argument locations. Algorithmically it depends on SSE2 instructions, plus the BLAKE3 constants encoded in `_RDATA`.

No headers are included because the code is stand-alone assembly, but it implicitly depends on external code using matching prototypes and selecting this backend only on CPUs that satisfy the SSE2 requirement. The duplicate public names with and without underscores again show dependence on external linkage conventions rather than internal type checking.

## Integration Points
This file integrates through its exported procedure names and its assumption that callers pass BLAKE3 inputs in the same layout as the C and Unix assembly variants. `blake3_hash_many_sse2` is designed to plug into a dispatcher or higher-level hashing loop that can supply an array of input pointers and receive tightly packed 32-byte chaining values. `blake3_compress_in_place_sse2` and `blake3_compress_xof_sse2` act as lower-level primitives for single-block update and XOF generation paths.

The file naming and one-to-one symbol parity with the GNU Windows assembly file indicate this is the MSVC-assembler twin of the same backend. That relationship is inferred from the listed files’ naming and exports.

## Risks
The largest risk is maintenance divergence between this MASM source and the GNU Windows source because they encode the same algorithm in different assembler dialects. Any fix to message permutation, flag handling, or tail processing would need to be replicated carefully. The routine also relies on many hard-coded stack offsets and label-driven control transfers; that is efficient but brittle if the function signature changes.

The SSE2 implementation uses hand-built mask blends instead of native SSE4.1 `pblendw`, so the message schedule permutation is dense and easy to misread. Tail paths for two and one remaining inputs are separate implementations rather than simple wrappers, which increases the chance of edge-case mismatches for counters or end flags. As with all handwritten assembly, there are no compile-time guards against buffer mis-sizing or aliasing.

## Test and Build Signals
Build signals are explicit: `_TEXT` and `_RDATA` segments, MASM `PROC` blocks, `ALIGN`, and `END` mark this as an MSVC-oriented source file. The exported aliases, constant table layout, and restored nonvolatile XMM registers are all strong indicators that the file is written to satisfy the Windows x64 ABI precisely.

There are no inline tests. Useful verification signals visible from the source are the presence of dedicated tail paths, the restoration of all saved callee-saved SIMD registers before return, and the exact match in public API surface with the sibling GNU assembly source. External correctness testing would need to compare outputs against known BLAKE3 vectors or another backend, but that evidence is outside this file.
