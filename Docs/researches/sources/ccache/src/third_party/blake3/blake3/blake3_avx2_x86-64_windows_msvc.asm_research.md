# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx2_x86-64_windows_msvc.asm

## Purpose
This file is the MASM/MSVC-flavored Windows x86-64 AVX2 implementation of `blake3_hash_many_avx2`. It performs the same parallel multi-input BLAKE3 compression work as the Unix and MinGW assembly files, but is expressed in MASM syntax and organized with named labels such as `outerloop8`, `final7blocks`, `innerloop4`, `innerloop2`, and `innerloop1`.

## Important APIs/Data Structures
- Public entry points: `blake3_hash_many_avx2` and `_blake3_hash_many_avx2`.
- Named control-flow regions:
  - `outerloop8` / `innerloop8` for the 8-lane fast path.
  - `final7blocks`, `final3blocks`, `final1blocks` for tail dispatch.
  - `roundloop4`, `roundloop2`, `roundloop1` and matching `endroundloop*` labels for reduced-width round execution.
  - `unwind` for shared function exit.
- `_RDATA` constants define lane offsets, repeated IV words, block length vectors, byte-shuffle masks, comparison mask, and scalar IV words.
- The stack frame stores transposed message chunks, evolving counter vectors, flag lanes, and saved Windows nonvolatile XMM registers.

## Control Flow
- Prologue:
  - Saves nonvolatile GPRs and `xmm6`-`xmm15`.
  - Aligns the stack.
  - Normalizes Windows register arguments into the internal register usage pattern.
  - Builds vectorized counter state using `ADD0`, `ADD1`, and `CMP_MSB_MASK`.
- `outerloop8` handles batches of 8 inputs:
  - Broadcasts the key into YMM state.
  - Loads 8 input pointers.
  - For each 64-byte block, gathers and transposes words from all 8 inputs.
  - Runs the 7-round BLAKE3 mixing sequence using AVX2 operations and explicit message reshuffles.
  - Stores 8 output chaining values, advances output/input pointers, and updates per-lane counters.
- If fewer than 8 inputs remain:
  - `final7blocks` conditionally enters the 4-lane code.
  - `final3blocks` conditionally enters the 2-lane code.
  - `final1blocks` conditionally enters the scalar-width XMM code.
- `unwind` centralizes `vzeroupper`, register restoration, and return.

## Dependencies
- Requires AVX2 and MASM/MSVC support for Intel-syntax vector assembly and PE/COFF sections.
- Depends on Windows x64 ABI rules, including preservation of nonvolatile vector registers.
- Depends on external BLAKE3 contracts for argument ordering, key and counter semantics, output layout, and runtime CPU-feature dispatch.

## Integration Points
- This file is the MSVC build-system endpoint for the BLAKE3 AVX2 “hash many” primitive.
- It should remain output-compatible with the GNU Windows `.S` version and the Unix assembly backend so platform choice does not affect digest results.
- The named labels make it easier for platform-specific debugging or profiling tools to attribute time to 8-, 4-, 2-, and 1-lane code paths.

## Risks
- MASM syntax and Windows ABI details make the file fragile to mechanical edits or cross-porting changes from the GAS versions.
- The function contains separate round loops for different lane counts; fixes applied to one path can be missed in another.
- Counter carry handling is manual and vectorized; a subtle bug there would only appear on larger counters or incrementing multi-input workloads.
- Performance-oriented scheduling choices such as explicit `nop`s and hand-managed stack temporaries may be correct but non-obvious, increasing maintenance cost.

## Test/Build Signals
- Build signals:
  - Uses MASM constructs such as `PROC`, `ENDP`, `_TEXT`, and `_RDATA`, so it is intended specifically for the MSVC toolchain.
  - The split between code and constant segments makes this a standalone assembly module selected by the Windows/MSVC build.
- Test signals:
  - Correctness tests should cover parity with portable BLAKE3 and the two sibling AVX2 assembly files.
  - Cases with `num_inputs` equal to 1, 2, 4, 8, and mixed remainders are important because each uses distinct label regions.
  - Multi-block inputs, nonzero starting counters, and last-block flag transitions are the highest-value regression checks.
