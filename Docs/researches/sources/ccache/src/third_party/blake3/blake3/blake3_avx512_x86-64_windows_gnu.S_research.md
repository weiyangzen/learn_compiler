# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx512_x86-64_windows_gnu.S

## Purpose

This file is the Windows GNU-assembler AVX-512 backend for the vendored BLAKE3 code under ccache. It provides optimized x86-64 assembly implementations of the same core operations as the Unix file except for the many-output XOF helper:

- `blake3_hash_many_avx512` / `_blake3_hash_many_avx512`
- `blake3_compress_in_place_avx512` / `_blake3_compress_in_place_avx512`
- `blake3_compress_xof_avx512` / `_blake3_compress_xof_avx512`

Its main job is to adapt the AVX-512 BLAKE3 vector code to the Windows x64 calling convention used by GNU toolchains, including the required preservation of nonvolatile XMM registers.

## Important APIs/Data Structures

### Exported entry points

- `blake3_hash_many_avx512`
  Multi-input hashing entry point. It hashes up to 16 independent inputs at once using ZMM vectors and then handles smaller tails with narrower vector widths.

- `blake3_compress_in_place_avx512`
  Single-block BLAKE3 compression that updates the caller’s chaining value buffer in place.

- `blake3_compress_xof_avx512`
  Single-block BLAKE3 XOF compression that writes a full 64-byte output block to a caller-provided output pointer.

### Embedded constants

- `INDEX0`, `INDEX1`
  Message transpose/permutation tables used in the 16-lane `hash_many` path.

- `ADD0`, `ADD1`, `ADD16`
  Helpers for vectorized counter initialization and carry propagation.

- `BLAKE3_BLOCK_LEN`
  Constant block size word `64`.

- `BLAKE3_IV`, `BLAKE3_IV_0..3`
  BLAKE3 initialization vector words.

### ABI-relevant saved state

- `hash_many` saves `rdi`, `rsi`, `rbx`, `rbp`, `r12..r15`, plus XMM6-XMM15.
- `compress_*` save and restore XMM6-XMM9 because those registers are nonvolatile on Windows x64 and are used as temporaries in the round logic.
- Additional arguments are read from Windows stack-home positions rather than the SysV register layout.

## Control Flow

### `blake3_hash_many_avx512`

1. Saves all required nonvolatile GPRs and XMM registers, aligns the stack to 64 bytes, and remaps Windows argument registers into the logical roles used by the shared algorithm:
   - `rcx -> rdi` for input pointer array
   - `rdx -> rsi` for input count
   - `r8  -> rdx` for block count
   - `r9  -> rcx` for key/chaining value pointer
   - later stack arguments provide counter, flags, and output pointer
2. Loads the 64-bit base counter from the stack, broadcasts low/high words, applies lane offsets from `ADD0`, and uses a mask register to disable inactive lanes.
3. Stores prepared counter vectors and total byte length to scratch space.
4. Runs the main 16-lane loop when at least 16 inputs remain:
   - Broadcasts key/state words.
   - Combines start/end flags and updates the final-block flag when the byte loop reaches total block bytes.
   - Gathers message words from 16 input pointers and transposes them into vector lanes.
   - Prefetches future blocks.
   - Executes the unrolled BLAKE3 round schedule over ZMM vectors.
   - Reassembles lane-local outputs and stores 16 digests to the output buffer.
   - Advances counters, input pointer array, and output pointer.
5. Falls back through narrower residual paths for counts with 8, 4, 2, or 1 remaining input(s).
6. Executes `vzeroupper`, restores XMM6-XMM15 and saved GPRs, and returns.

### `blake3_compress_in_place_avx512`

1. Allocates 72 bytes of stack space and saves XMM6-XMM9.
2. Loads the chaining value from `rcx` and the message block from `rdx`.
3. Reads block length and flags from register/stack locations defined by the Windows x64 ABI, then packs them with the 64-bit counter from `r9`.
4. Rearranges message words into the order used by the BLAKE3 round function.
5. Runs the 7-round compression loop with the same vectorized quarter-round sequence used by the Unix file.
6. Finalizes by xoring the low and high halves and writes the updated chaining value back to `[rcx]` and `[rcx+0x10]`.
7. Restores saved XMM registers and returns.

### `blake3_compress_xof_avx512`

1. Uses the same prologue and compression loop as `compress_in_place`.
2. Reads the output pointer from a stack argument (`[rsp+0x78]` after local allocation).
3. After the rounds, emits both the normal low-half result and the XOF-specific high-half xor with the original chaining value.
4. Stores four XMM chunks, producing a 64-byte XOF block, restores XMM6-XMM9, and returns.

### Notable omission versus Unix file

- This Windows GNU file does not define `blake3_xof_many_avx512`.
- The absence is structurally significant: the Windows backend here covers multi-input hashing and single-block compression/XOF, but not the Unix file’s many-output XOF helper.

## Dependencies

- ISA requirements:
  - AVX-512 vector operations and mask registers in the main path
  - AVX2/YMM operations in tail handling
  - scalar integer instructions for counters, flags, and ABI shims
- Toolchain / object format dependencies:
  - GNU assembler Intel syntax on Windows
  - `.section .text` and `.section .rdata` layout consistent with COFF/MinGW-style assembly
- ABI dependency:
  - Correct Windows x64 calling convention, especially for stack-passed trailing parameters and nonvolatile XMM preservation.

## Integration Points

- Intended to be linked into the vendored BLAKE3 library and selected by runtime CPU feature dispatch on Windows GNU builds.
- The exported underscored and non-underscored symbols help match naming differences across callers and linkers.
- `hash_many` is the parallel tree/chunk hashing accelerator for Windows builds.
- `compress_in_place` and `compress_xof` support the lower-level single-block BLAKE3 operations that the higher-level C implementation orchestrates.
- Because `xof_many` is absent, Windows integration likely relies on a different implementation or repeated single-block XOF calls for many-output generation.

## Risks

- ABI mismatch risk is higher here than in portable C because the function manually rehomes arguments and reads extra parameters from exact stack offsets.
- Windows register-preservation risk: forgetting to save or restore any nonvolatile XMM register would create hard-to-debug caller corruption.
- Feature-dispatch risk remains: these routines require AVX-512 support and must never be called on unsupported hardware.
- Duplication risk: the core round logic is repeated across width-specific tails and across Unix/Windows source files, increasing the chance of backend drift.
- Functional coverage risk: the lack of `xof_many` means Windows behavior depends on some external fallback path, which must stay semantically aligned with the Unix AVX-512 implementation.

## Test/Build Signals

- Build signals from the source:
  - The file targets GNU-style assembly on Windows, not MASM syntax.
  - It uses `.rdata` for read-only constants.
  - The prologues explicitly satisfy Windows nonvolatile-register expectations for both GPRs and XMM registers.
- Behavioral signals worth validating in tests:
  - `hash_many` should match a portable backend for counts spanning the 16-lane main path and 8/4/2/1 tails.
  - `compress_in_place` and `compress_xof` should match BLAKE3 reference vectors across varying counters, block lengths, and flags.
  - Cross-platform parity tests should confirm that Windows and Unix AVX-512 backends produce identical outputs for the same inputs.
  - Build/link tests should verify that callers resolve the intended symbol names and that no missing `xof_many` expectation leaks into Windows builds.
- This task did not compile or execute the code; the test/build signals are inferred from the assembly and exported symbol set only.
