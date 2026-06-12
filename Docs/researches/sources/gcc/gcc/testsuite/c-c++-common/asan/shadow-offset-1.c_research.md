# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/shadow-offset-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `shadow-offset-1.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly.

## Important APIs and Data Structures
- Functions under test: `f`.
- Most of the semantic load lives in DejaGnu directives attached to specific lines, so source layout and exact declarations matter.

## Control Flow
There is little or no user-visible runtime flow. The source arrangement exists to provoke AddressSanitizer instrumentation decisions, tree-dump output, or section registration counts during compilation.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-fno-sanitize=address -fsanitize=kernel-address --param asan-instrumentation-with-call-threshold=100 -fasan-shadow-offset=12345 -fdump-tree-sanopt" } */`.
- Target gating matters: `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/shadow-offset-1.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-tree-dump "12345" "sanopt" }  } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-fno-sanitize=address -fsanitize=kernel-address --param asan-instrumentation-with-call-threshold=100 -fasan-shadow-offset=12345 -fdump-tree-sanopt" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-tree-dump "12345" "sanopt" }  } */`.
- Target gating: `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.
