# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-broadcast-pr87767-1.c

## Purpose
PR target/87767. Within the GCC i386 testsuite, this file is a codegen regression for `avx512f broadcast pr87767 1` on AVX-512F code generation or execution.

## Important APIs/Data Structures
- Helper macros or macro-driven APIs: `FOO`, `VTYPE`.
- Important types or data containers: `CONSTANT`.
- Function attributes guide code generation with: `vector_size (64`, `noipa`.

## Control Flow
- DejaGNU compiles the file with the requested `dg-options`, but does not execute it.
- The C body is shaped to force a specific lowering path, typically through wrapper functions, vector typedefs, helper macros, or direct AVX-512 intrinsics.
- `dg-final` checks then scan the generated assembler or dumps for expected instructions, counts, or the absence of fallback sequences.

## Dependencies
- Compiler configuration depends on: `"-O2 -mavx512f -mavx512dq"`.
- Execution mode is declared through `compile`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- The backend integration point is explicit: success is determined by matching GCC’s emitted assembler or dump text against the `dg-final` expectations in this file.
- Compile-time customization is routed through local defines such as `CONSTANT`, `FOO`.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic, register-allocation, or formatting changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key compile flags: `"-O2 -mavx512f -mavx512dq"`.
- Additional target-specific options: `"-fno-PIE" { target ia32`, `"-mdynamic-no-pic" { target { *-*-darwin* && ia32`.
- `dg-final` validation hooks present: `{ scan-assembler-times "\[^\n\]*\\\{1to8\\\}" 2 { target { ! ia32`, `{ scan-assembler-times "\[^\n\]*\\\{1to16\\\}" 2`, `{ scan-assembler-times "vpbroadcastd\[\\t \]+%(?:r|e)\[^\n\]*, %zmm\[0-9\]+" 3`, `{ scan-assembler-times "vpbroadcastq\[\\t \]+%r\[^\n\]*, %zmm\[0-9\]+" 3 { target { ! ia32`.
