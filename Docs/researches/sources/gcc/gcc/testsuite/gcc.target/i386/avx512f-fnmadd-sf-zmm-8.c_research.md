# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-fnmadd-sf-zmm-8.c

## Purpose
This file is a compile-only AVX-512 testsuite case for `avx512f fnmadd sf zmm 8`. It exists to make GCC emit a specific pattern and to validate that output with DejaGNU assembler checks.

## Important APIs/Data Structures
- The file is mostly directive- and macro-driven; its main API surface is the DejaGNU harness plus whatever helpers are pulled in through its includes.

## Control Flow
- DejaGNU compiles the file with the requested `dg-options`, but does not execute it.
- The C body is shaped to force a specific lowering path, typically through wrapper functions, vector typedefs, helper macros, or direct AVX-512 intrinsics.
- `dg-final` checks then scan the generated assembler or dumps for expected instructions, counts, or the absence of fallback sequences.

## Dependencies
- Direct includes: `"avx512-fma-8.h"`.
- Compiler configuration depends on: `"-mavx512f -O2"`.
- Execution mode is declared through `compile { target { ! ia32`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- The backend integration point is explicit: success is determined by matching GCC’s emitted assembler or dump text against the `dg-final` expectations in this file.
- Compile-time customization is routed through local defines such as `type`, `vec`, `op`, `suffix`, `SCALAR`.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic, register-allocation, or formatting changes can fail the test without a real semantic regression.
- Floating-point expectations depend on exact lowering and rounding behavior, making the test sensitive to fast-math settings, immediate operands, and mask/merge edge cases.

## Test/Build Signals
- DejaGNU mode: `compile { target { ! ia32`.
- Key compile flags: `"-mavx512f -O2"`.
- `dg-final` validation hooks present: `{ scan-assembler-times "vbroadcastss\[^\n\]*%zmm\[0-9\]+" 1`, `{ scan-assembler-times "vfnmadd...ps\[ \\t\]+%zmm\[0-9\]+, %zmm\[0-9\]+, %zmm0" 1`.
