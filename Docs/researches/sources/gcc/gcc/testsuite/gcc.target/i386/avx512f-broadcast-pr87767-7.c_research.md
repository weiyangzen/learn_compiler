# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-broadcast-pr87767-7.c

## Purpose
PR target/87767. Within the GCC i386 testsuite, this file is a codegen regression for `avx512f broadcast pr87767 7` on AVX-512F code generation or execution.

## Important APIs/Data Structures
- Helper macros or macro-driven APIs: `FOO`, `SUFFIX`, `FOOZ`.
- Function attributes guide code generation with: `noipa`.

## Control Flow
- DejaGNU compiles the file with the requested `dg-options`, but does not execute it.
- The C body is shaped to force a specific lowering path, typically through wrapper functions, vector typedefs, helper macros, or direct AVX-512 intrinsics.
- `dg-final` checks then scan the generated assembler or dumps for expected instructions, counts, or the absence of fallback sequences.

## Dependencies
- Compiler configuration depends on: `"-O2 -mavx512f -mavx512vl"`.
- Execution mode is declared through `compile`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- The backend integration point is explicit: success is determined by matching GCC’s emitted assembler or dump text against the `dg-final` expectations in this file.
- Compile-time customization is routed through local defines such as `CONSTANT`, `FOO`, `FOOZ`.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic, register-allocation, or formatting changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key compile flags: `"-O2 -mavx512f -mavx512vl"`.
- Additional target-specific options: `"-fno-PIE" { target ia32`, `"-mdynamic-no-pic" { target { *-*-darwin* && ia32`.
- `dg-final` validation hooks present: `{ scan-assembler-times "vadd\[^\n\]*\\\{1to2\\\}" 1`, `{ scan-assembler-times "vadd\[^\n\]*\\\{1to4\\\}" 2`, `{ scan-assembler-times "vadd\[^\n\]*\\\{1to8\\\}" 2`, `{ scan-assembler-times "vadd\[^\n\]*\\\{1to16\\\}" 1`, `{ scan-assembler-times "vsub\[^\n\]*\\\{1to2\\\}" 1`, `{ scan-assembler-times "vsub\[^\n\]*\\\{1to4\\\}" 2`, and 26 more.
