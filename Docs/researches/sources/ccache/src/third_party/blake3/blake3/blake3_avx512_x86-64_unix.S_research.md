# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx512_x86-64_unix.S

## Purpose

This file is the Unix-family AVX-512 assembly backend for BLAKE3 operations bundled inside ccache's vendored BLAKE3 implementation. It exposes hand-written x86-64 entry points for high-throughput hashing and extendable-output generation:

- `blake3_hash_many_avx512` / `_blake3_hash_many_avx512`
- `blake3_compress_in_place_avx512` / `_blake3_compress_in_place_avx512`
- `blake3_compress_xof_avx512` / `_blake3_compress_xof_avx512`
- `blake3_xof_many_avx512` / `_blake3_xof_many_avx512`

The code is tuned for SysV-style x86-64 calling conventions on Unix targets, with small preprocessor variations for ELF/Linux, CET, and Apple section naming. The main role is to accelerate the BLAKE3 compression and many-input hashing paths by packing multiple independent inputs into AVX-512 vector lanes.

## Important APIs/Data Structures

### Exported entry points

- `blake3_hash_many_avx512`
  Consumes an array of input pointers, a count, block count, key/chaining value words, counter, block length, flags, start flags, end flags, and an output pointer. It processes up to 16 independent inputs at once in ZMM registers, then falls back to 8-, 4-, 2-, and 1-lane tails.

- `blake3_compress_in_place_avx512`
  Performs a single BLAKE3 compression and writes the updated chaining value back to the input state buffer.

- `blake3_compress_xof_avx512`
  Performs a single BLAKE3 compression in XOF mode and writes 64 output bytes derived from the post-round state.

- `blake3_xof_many_avx512`
  Unix-only in this file. It emits XOF output for many output blocks, using a 16-lane AVX-512 path plus narrower tail paths for 8/4/2/1 outputs.

### Embedded constants

- `INDEX0`, `INDEX1`
  Permutation tables used by `vpermt2d` / `vpermi2d` when transposing gathered message words into lane-major order.

- `ADD0`, `ADD1`, `ADD16`
  Counter increment helpers. `ADD0` seeds lane-local offsets, `ADD1` increments the high 32-bit word on carry, and `ADD16` advances 16 counters after each full 16-way batch.

- `BLAKE3_BLOCK_LEN`
  Constant `64`, broadcast into vector state as the block length word.

- `BLAKE3_IV`, `BLAKE3_IV_0..3`
  The four BLAKE3 IV words used to initialize the second half of the compression state.

### Scratch / implicit data layout

- The stack stores vectorized low/high counter words for active lanes, the total byte length (`blocks << 6`), and the currently active flag word.
- `hash_many` treats the first argument as an array of pointers to input buffers. The 16-lane path loads 16 pointers from `[rdi .. rdi+0x78]`.
- `compress_*` treat the first argument as an 8-word chaining value, and the second as a 64-byte message block.
- `xof_many` uses the first stack-passed argument as the output-block count and updates an output cursor as it emits 64-byte digests.

## Control Flow

### File-level setup

- Emits `.note.GNU-stack` on Linux ELF targets.
- Optionally includes CET support and injects `_CET_ENDBR` at function entries.
- Selects `.text` or `.section .text` depending on Apple vs non-Apple assemblers.

### `blake3_hash_many_avx512`

1. Saves SysV callee-saved GPRs, aligns the stack to 64 bytes, and builds a lane-activity mask from the `count`-related byte argument.
2. Broadcasts the 64-bit base counter into low/high 32-bit vectors, adds lane-local offsets from `ADD0`, and masks out inactive lanes.
3. Stores prepared counter vectors plus total byte count on the stack.
4. If at least 16 inputs remain, enters the 16-lane loop:
   - Broadcasts the 8 key/state words into `zmm0..zmm7`.
   - Derives the initial flags word from start/end flag bytes and updates it when the last block is reached.
   - Gathers 16 independent input blocks by loading from 16 input pointers, then transposes them with `vpunpck*`, `vshufps`, and `vpermt2d` into message vectors.
   - Prefetches future input data.
   - Runs the unrolled BLAKE3 round schedule in vector form, mixing message vectors, chaining value, IV words, counters, block length, and flags.
   - Reassembles per-input outputs and stores 16 digests (16 x 32 bytes = 512 bytes) to the output buffer.
   - Advances counters with `ADD16`, advances the input pointer table by 16 entries, and advances the output pointer by 512 bytes.
5. If fewer than 16 inputs remain, falls through into progressively narrower tails:
   - 8-way AVX2/YMM path
   - 4-way AVX-512/XMM-broadcast path
   - 2-way YMM path
   - scalar-width XMM path
6. Executes `vzeroupper`, restores registers, and returns.

### `blake3_compress_in_place_avx512`

1. Loads the 8-word chaining value from `rdi`.
2. Packs the 64-bit counter from `rcx` and the block length plus flags bytes from `rdx`/`r8b` into a 128-bit vector.
3. Loads the 64-byte message block from `rsi`, rearranging words into the order expected by the BLAKE3 round function.
4. Runs 7 loop iterations, each implementing one BLAKE3 round pair plus the message schedule permutation.
5. Finalizes with `state ^= low_half` / `state ^= high_half` and writes the new chaining value back to `[rdi]` and `[rdi+0x10]`.

### `blake3_compress_xof_avx512`

This follows the same compression core as `compress_in_place`, but finalization differs:

1. Produces the normal low-half output words.
2. Also xors the high-half state with the original chaining value loaded from `[rdi]`.
3. Stores four XMM chunks to the caller-provided output pointer in `r9`, yielding the 64-byte XOF block.

### `blake3_xof_many_avx512`

1. Reads the output-block count from the first stack-passed argument.
2. If the count is `<= 1`, uses a single-block XMM compression/XOF path similar to `compress_xof_avx512`.
3. Otherwise, allocates aligned stack scratch and seeds vector counters.
4. Processes as many 16-output groups as possible with a full AVX-512 path:
   - Broadcasts the chaining value and message block words.
   - Builds vectorized counter/flag state per output block.
   - Runs the unrolled BLAKE3 rounds.
   - Writes 16 XOF outputs (16 x 64 bytes = 1024 bytes) and advances the counter vector and output pointer.
5. Handles tail counts with dedicated 8-, 4-, 2-, and 1-output paths, each using the same round logic at narrower widths and storing only the required number of 64-byte outputs.
6. Executes `vzeroupper`, restores the frame, and returns.

## Dependencies

- ISA requirements inferred from instructions:
  - AVX-512F / AVX-512VL style operations (`zmm`, mask registers `k1..k4`, `vpermt2d`, `vpermi2d`, `vpblendmd`, `vmovdqu32`)
  - AVX2/YMM for tail paths
  - BMI-independent integer instructions only
- Assembler / object format dependencies:
  - Intel syntax GNU assembler source
  - ELF/Linux handling for `.note.GNU-stack`
  - optional CET support via `_CET_ENDBR`
  - Apple-specific section directive differences
- Algorithm dependency:
  - Exact BLAKE3 round schedule and IV constants must match the higher-level C dispatcher and portable implementations.

## Integration Points

- These symbols are meant to be called by the vendored BLAKE3 C runtime after CPU feature detection selects the AVX-512 backend.
- The dual exported names with and without leading underscores accommodate toolchain/platform naming differences.
- `hash_many` integrates with tree hashing and parent/chunk processing logic by accepting many input pointers and emitting a packed digest array.
- `compress_in_place` and `compress_xof` integrate with single-block compression paths used elsewhere in the BLAKE3 implementation.
- `xof_many` is the Unix-side helper for generating multiple consecutive XOF outputs from one state/counter stream, likely consumed by code that needs more than one 64-byte output block.

## Risks

- ABI fragility: this code depends on exact SysV register/stack argument placement, including byte-sized flag arguments read from stack slots. Any prototype drift in the C declarations would silently corrupt results.
- ISA gating risk: executing these entry points on CPUs without the required AVX-512 feature set would fault. Correct runtime dispatch is mandatory.
- Maintenance risk: the round logic is fully unrolled and repeated across 16/8/4/2/1-lane paths, making consistency bugs easy to introduce during updates.
- Portability risk: preprocessor branches for Apple, ELF, and CET reduce source duplication but make assembler compatibility assumptions easy to break.
- Alignment / stack-layout risk: the file relies on 64-byte stack alignment for vector spills and reloads.
- Tail-path divergence risk: `hash_many` and `xof_many` both switch among multiple width-specific implementations; a bug in any one path could affect only certain residual counts and be hard to catch.

## Test/Build Signals

- Build signals from the source:
  - The file is intended for GNU-style assemblers using Intel syntax.
  - Linux builds should emit a non-executable stack note.
  - CET-enabled ELF builds may include `endbr` depending on headers/macros.
  - Apple builds use `.text` and `.static_data` instead of ELF section names.
- Behavioral signals worth validating in tests:
  - `hash_many` should agree with a portable BLAKE3 implementation for counts covering 1, 2, 4, 8, 16, and mixed residual values.
  - `compress_in_place` and `compress_xof` should match official BLAKE3 test vectors, especially around flags and counter overflow from low to high 32-bit words.
  - `xof_many` should be checked for multi-block output continuity across 1/2/4/8/16 boundaries.
- This task did not run the assembler, unit tests, or runtime validation; the signals above are inferred from source structure only.
