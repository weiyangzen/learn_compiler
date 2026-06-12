# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/sanitize-all-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `sanitize-all-1.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly.

## Important APIs and Data Structures
- Functions under test: `main`.
- File-scope state worth noticing: `volatile int ten = 10;`.

## Control Flow
There is little or no user-visible runtime flow. The source arrangement exists to provoke AddressSanitizer instrumentation decisions, tree-dump output, or section registration counts during compilation.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-fno-sanitize=all" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/sanitize-all-1.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-assembler-not "__asan_load" } } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-fno-sanitize=all" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-assembler-not "__asan_load" } } */`.
