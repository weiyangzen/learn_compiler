# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vreinterpret.c

## Purpose
Provides an exhaustive bit-pattern regression test for the `vreinterpret*` and `vreinterpretq*` intrinsic families. The goal is to ensure GCC preserves raw lane bits exactly while retyping vectors across signed integer, unsigned integer, polynomial, and floating-point views for both 64-bit and 128-bit vectors.

## Important APIs/data structures
- The file contains a very large matrix of `expected_*` arrays, grouped by destination type (`s8`, `s16`, `u8`, `u16`, `p8`, and their `q_` forms, among many others) and source-pattern variant index.
- Around the execution section, macros `TEST_VREINTERPRET`, `TEST_VREINTERPRET_POLY`, and `TEST_VREINTERPRET_FP` abstract integer, polynomial, and floating-point reinterpret calls and then immediately check the stored bits.
- The macros use `VLOAD`-style harness inputs and compare raw stored representations via `CHECK` or `CHECK_FP`, emphasizing representation fidelity rather than arithmetic behavior.

## Control flow
1. `exec_vreinterpret` declares the relevant source and destination vectors for a large set of type reinterpretations.
2. It loads canonical source patterns from the shared harness buffers.
3. It repeatedly invokes the reinterpret macros for many source/destination type combinations and vector widths, checking each result immediately against the associated `expected_*` table.
4. `main` calls `exec_vreinterpret`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.
- The file is self-contained in terms of execution logic; it does not delegate to an `.inc` template.

## Integration points
- This file validates GCC’s overload binding and backend lowering for a very broad swath of reinterpret intrinsics in one place.
- It is especially important for ensuring that type-changing builtins do not accidentally trigger conversions, lane reshuffles, or sign-extension behavior.

## Risks
- The test is highly endian- and layout-sensitive because it compares exact stored hex patterns.
- Its size makes maintenance harder than most files in the directory; a reader must map many numbered expected tables back to specific source/destination combinations.
- Because checks are immediate and numerous, a shared harness bug could create a noisy failure set.

## Test/build signals
- No local `dg-*` directives are visible in the file.
- The primary success signal is that every reinterpret intrinsic leaves the bit pattern unchanged in the exact way each `expected_*` table encodes for both 64-bit and 128-bit vectors.
