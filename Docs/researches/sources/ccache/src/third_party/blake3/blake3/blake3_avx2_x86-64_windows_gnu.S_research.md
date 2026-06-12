# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx2_x86-64_windows_gnu.S

## Purpose
This file provides the Windows x86-64 GNU-assembler AVX2 implementation of `blake3_hash_many_avx2`. It is the Windows ABI counterpart to the Unix assembly file and performs the same job: hash many independent BLAKE3 inputs in parallel, with specialized paths for 8, 4, 2, and 1 remaining inputs.

## Important APIs/Data Structures
- Exported symbols: `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`.
- Windows-specific prologue state:
  - Incoming register arguments are remapped from `rcx`, `rdx`, `r8`, `r9`.
  - Additional arguments are read from stack home-space offsets.
  - Nonvolatile XMM registers `xmm6` through `xmm15` are saved and restored, matching the Windows x64 ABI.
- Read-only constants in `.rdata`: `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, `BLAKE3_IV`.
- Scratch stack storage mirrors the Unix implementation: transposed message vectors, flags, counters, and temporary round state.

## Control Flow
- The function starts with an ABI adaptation layer:
  - Saves nonvolatile GPRs and XMM registers.
  - Aligns the stack to 64 bytes.
  - Moves Windows argument registers into the internal register layout expected by the body.
- Main control flow matches the Unix implementation:
  - `num_inputs >= 8` enters the 8-lane AVX2 path.
  - Each block iteration transposes 8 independent 64-byte blocks into lane-major YMM vectors.
  - Seven BLAKE3 rounds are performed with vector add/xor/rotate steps and per-round message reshuffling.
  - Outputs are written as contiguous chaining values and counters are advanced.
- Remaining inputs are processed by tail sections selected with `test rsi, 0x4`, `0x2`, and `0x1`.
- The epilogue restores saved XMM nonvolatiles, issues `vzeroupper`, restores GPRs, and returns.

## Dependencies
- Requires AVX2-capable x86-64 hardware and a Windows GNU assembler toolchain capable of Intel-syntax assembly.
- Depends on the Windows x64 ABI, especially the requirement to preserve `xmm6`-`xmm15`.
- Shares external semantic dependencies with the rest of vendored BLAKE3: key schedule format, block size, flags, output layout, and runtime feature dispatch.

## Integration Points
- Used when the project builds the GNU/MinGW-flavored Windows assembly backend for BLAKE3 AVX2 hashing.
- Must remain behaviorally identical to the Unix and MSVC AVX2 implementations so higher-level code can select among them by platform/toolchain only.
- The file integrates with dispatch code that decides when AVX2 is available and when `hash_many` should use this backend instead of AVX-512 or portable code.

## Risks
- ABI mistakes are a primary failure mode here: stack home-space offsets and nonvolatile XMM preservation differ from Unix and are easy to break during refactors.
- The code duplicates large algorithmic sections across lane-count specializations, increasing the chance of a tail-only correctness bug.
- Toolchain-specific syntax and relocation behavior can diverge from MASM and GAS-on-Unix, so changes must be checked on the intended Windows GNU assembler path.
- Any mismatch with the sibling AVX2 implementations can create platform-only digest discrepancies that are hard to trace.

## Test/Build Signals
- Build signals:
  - Uses `.section .text` and `.section .rdata`, indicating PE/COFF-oriented GNU assembly.
  - Explicit XMM save/restore is a strong indicator that this file is written for the Windows x64 ABI rather than SysV.
- Test signals:
  - Platform parity tests should compare outputs from this file against portable BLAKE3 and the other AVX2 backends for identical inputs and flags.
  - Tail coverage for 1/2/4/8 inputs and multi-block chains is especially important.
  - Because the function mixes AVX and XMM state, integration tests should exercise calls from code that may also use SSE/AVX to catch state-transition issues.
