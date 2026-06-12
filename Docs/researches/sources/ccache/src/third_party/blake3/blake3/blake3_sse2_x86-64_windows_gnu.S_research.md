# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse2_x86-64_windows_gnu.S

## Purpose
This file provides a GNU-style x86-64 Windows assembly implementation of three BLAKE3 SSE2 entry points: `blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, and `blake3_compress_xof_sse2`, plus underscore-prefixed aliases for the same ABI surface. Its main role is to supply a hand-vectorized backend for Windows builds that use GNU assembler syntax rather than the MSVC assembler dialect.

## Important APIs and Data Structures
Exported symbols are `blake3_hash_many_sse2`, `_blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, `_blake3_compress_in_place_sse2`, `blake3_compress_xof_sse2`, and `_blake3_compress_xof_sse2`. `blake3_hash_many_sse2` is the largest interface and processes up to four inputs in parallel, then falls back to two-input and one-input tails. The file-local constant table in `.rdata` contains `BLAKE3_IV`, lane-broadcast variants `BLAKE3_IV_0` through `BLAKE3_IV_3`, `BLAKE3_BLOCK_LEN`, carry helpers `ADD0` and `ADD1`, `CMP_MSB_MASK`, and several masks named `PBLENDW_*_MASK` that emulate SSE4.1 blend behavior using SSE2 bitwise operations.

The implementation keeps the BLAKE3 working state in XMM registers rather than an explicit C struct. Stack slots are used as a transient transpose buffer for message words, saved callee-saved XMM registers, and cached counter vectors. Control variables include the total byte count in `r15`, flags in general-purpose registers, and per-lane counters staged on the stack.

## Control Flow
`blake3_hash_many_sse2` starts with Windows x64 prologue logic, saves nonvolatile GPRs and XMM6-XMM15, aligns the stack to 64 bytes, and materializes vectorized counters and masks. When `num_inputs >= 4`, the `outerloop4` and `innerloop4` path loads four input pointers, transposes four 64-byte blocks into lane-major XMM vectors, runs seven BLAKE3 rounds with manual message permutation between rounds, and writes four chaining values to the output buffer. After each four-way batch it updates counters, advances the input/output pointers, and loops.

If fewer than four inputs remain, `final3blocks` branches into a two-input path when bit 1 of the remaining count is set, then `final1block` handles a single leftover input. Those tail paths reuse the same round structure but with fewer active lanes and narrower output writes. The compress helpers are separate straight-line routines: `blake3_compress_in_place_sse2` loads one chaining value and one block, performs seven rounds, xors the final state halves, and writes back 32 bytes; `blake3_compress_xof_sse2` performs the same compression core but emits the full 64-byte extendable-output layout.

## Dependencies
This file depends on SSE2 integer/vector instructions, x86-64 Windows calling conventions, and GNU/Clang-style assembler syntax such as `.intel_syntax noprefix`, `.section`, and RIP-relative constant loads. It also depends on the BLAKE3 parameterization embedded in the constant table: the IV words, block length of 64 bytes, seven rounds, counter splitting into low/high halves, and flag injection into the fourth state row.

The code has no C-level includes because it is self-contained assembly, but it implicitly depends on external declarations matching these symbol names and argument layouts. The use of underscore and non-underscore exports signals compatibility with multiple Windows toolchain naming expectations.

## Integration Points
The primary integration point is the exported ABI. From symbol naming alone, this file is intended to be called by the higher-level BLAKE3 implementation when SSE2 is available and the build is targeting Windows with GNU-style assembly. `blake3_hash_many_sse2` integrates with code that provides an array of input pointers, a key/chaining value, counters, block counts, flags, and a destination buffer laid out as consecutive 32-byte outputs. The compress functions integrate with single-block hashing paths that need either in-place chaining-value updates or 64-byte XOF output.

The dual presence of GNU and MSVC Windows assembly files suggests this file is one toolchain-specific implementation of a shared logical backend. That is an inference from symbol parity and file naming, not from any unseen build script.

## Risks
The file is highly sensitive to ABI mismatches. Stack offsets such as `[rbp+0x68]`, `[rbp+0x70]`, and `[rbp+0x90]` encode assumptions about Windows x64 shadow space and argument placement; a wrong prototype or calling convention would corrupt inputs silently. The round logic is handwritten and duplicated across four-way, two-way, one-way, in-place, and XOF paths, which raises maintenance risk if a future algorithm fix lands in only some variants.

Because this is SSE2-only code, it emulates blend-like behavior with mask/and/or sequences. That increases instruction count and makes the permutation code harder to audit. The counter vector generation also relies on signed-compare tricks with `CMP_MSB_MASK` to synthesize carries; that is correct only if the exact lane arithmetic contract is preserved. Finally, assembly has limited type safety, so output-stride, alignment, and aliasing mistakes would not be caught at compile time.

## Test and Build Signals
Build signals in the file include GNU assembler directives, a `.rdata` constant section, and RIP-relative addressing, all of which point to an ELF/COFF-capable GNU-style assembler path for Windows x86-64. The symbol aliases with and without leading underscores indicate linker-facing compatibility concerns. The use of only SSE2-era instructions, plus software-emulated blend masks, confirms this file is the lower-feature fallback among the listed SIMD backends.

There are no embedded tests or assertions. The strongest test signal visible here is structural parity with the single-block helpers and with the separate Windows/MSVC and SSE4.1 variants in the listed sources: all expose the same logical entry points and seven-round compression shape. In practice, correctness depends on external test vectors or cross-backend comparisons, but those are not present in this file.
