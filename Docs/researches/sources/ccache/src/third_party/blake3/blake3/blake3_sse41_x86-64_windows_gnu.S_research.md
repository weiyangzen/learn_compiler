# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse41_x86-64_windows_gnu.S

## Purpose
This file provides the Windows x86-64 GNU assembler implementation of BLAKE3 routines specialized for SSE4.1. It exports three entry points: `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`, each also exposed with a leading underscore alias. The code is performance-oriented and implements the low-level compression and multi-input hashing primitives used by a higher-level BLAKE3 integration.

## Important APIs and Data Structures
- Exported symbols:
  - `blake3_hash_many_sse41` / `_blake3_hash_many_sse41`
  - `blake3_compress_in_place_sse41` / `_blake3_compress_in_place_sse41`
  - `blake3_compress_xof_sse41` / `_blake3_compress_xof_sse41`
- Read-only constants in `.rdata`:
  - `BLAKE3_IV`, `BLAKE3_IV_0` through `BLAKE3_IV_3`: initialization vectors replicated for scalar and SIMD layouts.
  - `ROT16`, `ROT8`: byte-shuffle masks implementing BLAKE3 rotate steps via `pshufb`.
  - `ADD0`, `ADD1`: lane increment helpers used to derive four counters at once in `hash_many`.
  - `BLAKE3_BLOCK_LEN`: vectorized block length constant `64`.
  - `CMP_MSB_MASK`: sign-bit mask used to emulate unsigned carry/compare behavior for the 64-bit counter split across SIMD lanes.
- Working state is held almost entirely in XMM registers, with the stack used as a spill area for:
  - Saved nonvolatile XMM registers.
  - Transposed message words for 4-way hashing.
  - Running low/high counter vectors and per-lane control words.

## Control Flow
`blake3_hash_many_sse41` begins with a Windows ABI prologue, saves nonvolatile GPRs/XMM registers, builds SIMD counter lanes from the incoming counter and increment mask, and computes `blocks * 64` into `r15`. If at least four inputs remain, `outerloop4` processes four independent inputs in parallel. Each `innerloop4` iteration loads 64-byte chunks from four source pointers, transposes them into lane-major vectors, runs the BLAKE3 round function for seven rounds, and writes four chained outputs. After each completed input group it advances the output pointer, input-pointer array, and vectorized counters, then repeats until fewer than four inputs remain.

The remainder path is split explicitly. `final3blocks` checks `rsi & 2` to process two remaining inputs with a dual-lane round loop (`innerloop2` / `roundloop2`), updates the saved counters with `blendvps`, and then falls through to `final1block` if one input remains. `final1block` runs a scalar-in-shape but still SSE-based single-input path (`innerloop1` / `roundloop1`). If no remainder exists, control jumps directly to `unwind`, which restores all saved registers and returns.

`blake3_compress_in_place_sse41` is a single-state compression routine. It loads the chaining value from `rcx`, a 64-byte block from `rdx`, combines the block length, counter, and flags into the state vector, executes seven rounds, XOR-folds the result, and stores the updated chaining value back to `rcx`.

`blake3_compress_xof_sse41` shares the same round structure, but after the final XOR it also XORs with the original chaining value and writes a 64-byte extendable-output block to the output pointer loaded from the stack into `r10`.

## Dependencies
- Assumes an x86-64 Windows calling convention layout, including stack-passed trailing parameters and callee-saved XMM registers.
- Requires SSE4.1 instructions such as `pinsrd`, `pblendw`, and `blendvps`, plus SSSE3-style `pshufb`.
- Depends on external code to select this implementation only on compatible CPUs and to pass arguments in the exact ABI order expected by the assembly.
- Does not include any assembler-local macros or includes; all algorithmic structure is handwritten in this file.

## Integration Points
- The exported symbol names suggest these routines are linked as backend implementations for a broader BLAKE3 library, with both GNU-style and underscore-prefixed names to satisfy Windows toolchain/linker conventions.
- `hash_many` integrates at the tree hashing / batch hashing layer where multiple input pointers and per-job flags are supplied.
- `compress_in_place` integrates with chaining-value updates during normal chunk/block processing.
- `compress_xof` integrates with output derivation paths that need the 64-byte XOF block rather than just the next chaining value.
- The constant tables are private to this object file; consumers interact only through the exported procedures.

## Risks
- This file is tightly coupled to Windows x64 ABI details. Any mismatch in parameter order, stack offset assumptions, or preserved-register expectations will cause silent corruption.
- The logic is highly optimized and largely unannotated, so maintenance risk is high. Small edits can easily break counter propagation, flag placement, or message permutation ordering.
- CPU feature requirements are implicit in the instruction selection. If dispatched on unsupported hardware, failure will be immediate at runtime.
- The GNU assembler syntax version must stay semantically aligned with the corresponding MSVC/MASM implementation. Divergence between the two Windows variants would create toolchain-specific hash bugs that are difficult to diagnose.

## Test/Build Signals
- The file exports exactly the three expected SSE4.1 entry points and defines all local constants they reference, which is a basic completeness signal for standalone assembly linkage.
- Presence of both underscored and non-underscored global symbols indicates deliberate support for Windows GNU toolchain name resolution.
- No build logic is present in this file, so successful integration depends on external assembler invocation and CPU-dispatch tests elsewhere in the BLAKE3/ccache build.
- A practical validation signal for this file would be cross-checking its outputs against portable BLAKE3 implementations for `hash_many`, `compress_in_place`, and `compress_xof`, especially across 4-way, 2-way, and 1-way remainder paths.
