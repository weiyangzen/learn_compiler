# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-gather-2.c

## Purpose
Disabling epilogues until we find a better way to deal with scans. Within the GCC i386 testsuite, this file is a codegen regression for `avx512f gather 2` on AVX-512F code generation or execution.

## Important APIs/Data Structures
- The file is mostly directive- and macro-driven; its main API surface is the DejaGNU harness plus whatever helpers are pulled in through its includes.

## Control Flow
- DejaGNU compiles the file with the requested `dg-options`, but does not execute it.
- The C body is shaped to force a specific lowering path, typically through wrapper functions, vector typedefs, helper macros, or direct AVX-512 intrinsics.
- `dg-final` checks then scan the generated assembler or dumps for expected instructions, counts, or the absence of fallback sequences.

## Dependencies
- Direct includes: `"avx512f-gather-1.c"`.
- Compiler configuration depends on: `"-O3 -mavx512f -march=sapphirerapids -fdump-tree-vect-details -mprefer-vector-width=512"`.
- Execution mode is declared through `compile`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- The backend integration point is explicit: success is determined by matching GCC’s emitted assembler or dump text against the `dg-final` expectations in this file.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic, register-allocation, or formatting changes can fail the test without a real semantic regression.
- Indexed-memory tests depend on alias-free setup and stable addressing expressions; overly aggressive optimization could change the access shape that the test is trying to validate.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key compile flags: `"-O3 -mavx512f -march=sapphirerapids -fdump-tree-vect-details -mprefer-vector-width=512"`.
- Additional target-specific options: `"--param vect-epilogues-nomask=0"`.
- `dg-final` validation hooks present: `{ scan-assembler-not "gather\[^\n\]*ymm\[^\n\]*ymm"`, `{ scan-assembler-not "gather\[^\n\]*xmm\[^\n\]*ymm"`, `{ scan-assembler-not "gather\[^\n\]*ymm\[^\n\]*xmm"`, `{ scan-assembler-not "gather\[^\n\]*xmm\[^\n\]*xmm"`, `{ scan-tree-dump-times "vectorized 1 loops in function" 16 "vect"`.
