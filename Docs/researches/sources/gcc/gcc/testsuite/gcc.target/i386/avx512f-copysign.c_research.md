# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-copysign.c

## Purpose
This file is a compile-only AVX-512 testsuite case for `avx512f copysign`. It exists to make GCC emit a specific pattern and to validate that output with DejaGNU assembler checks.

## Important APIs/Data Structures
- Primary functions or entrypoints: `cs_df`, `cs_sf`, `cs_v2df`, `cs_v4df`, `cs_v8df`.
- Key intrinsics or builtins: `__builtin_copysign`, `__builtin_copysignf`, `__builtin_ia32_copysignpd`, `__builtin_ia32_copysignpd256`, `__builtin_ia32_copysignpd512`.
- Important types or data containers: `v2df`, `v4df`, `v8df`.
- Function attributes guide code generation with: `vector_size (16`, `vector_size (32`, `vector_size (64`.

## Control Flow
- DejaGNU compiles the file with the requested `dg-options`, but does not execute it.
- The C body centers on `cs_df`, `cs_sf`, `cs_v2df`, `cs_v4df`, `cs_v8df`, which force a specific lowering path through GCC.
- `dg-final` checks then scan the generated assembler or dumps for expected instructions, counts, or the absence of fallback sequences.

## Dependencies
- Compiler configuration depends on: `"-mavx512f -mno-avx512vl -mprefer-vector-width=512 -O2"`.
- Execution mode is declared through `compile { target { ! ia32`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- The backend integration point is explicit: success is determined by matching GCC’s emitted assembler or dump text against the `dg-final` expectations in this file.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic, register-allocation, or formatting changes can fail the test without a real semantic regression.
- Floating-point expectations depend on exact lowering and rounding behavior, making the test sensitive to fast-math settings, immediate operands, and mask/merge edge cases.

## Test/Build Signals
- DejaGNU mode: `compile { target { ! ia32`.
- Key compile flags: `"-mavx512f -mno-avx512vl -mprefer-vector-width=512 -O2"`.
- `dg-final` validation hooks present: `{ scan-assembler-times "vpternlog\[dq\]\[ \\t\]+\\\$(?:216|228|0xd8|0xe4)," 5`.
