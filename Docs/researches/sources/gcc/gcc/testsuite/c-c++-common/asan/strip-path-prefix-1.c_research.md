# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/strip-path-prefix-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `strip-path-prefix-1.c`. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal.

## Important APIs and Data Structures
- Functions under test: `main`.
- Headers pulled in by the test: `stdlib.h`.

## Control Flow
The executable path is intentionally short: memory is allocated, freed, and then accessed again so the sanitizer runtime reports the targeted use-after-free or related heap violation. The harness treats the crash text, not a normal exit code, as the success condition.

## Dependencies
- Direct source dependencies: `stdlib.h`.
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-fno-builtin-malloc -fno-builtin-free" } */`.
- Runtime environment dependencies are injected by the harness via `/* { dg-set-target-env-var ASAN_OPTIONS "strip_path_prefix='/'" } */`.
- Target gating matters: `/* { dg-skip-if "" { *-*-* } { "*" } { "-O2" } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/strip-path-prefix-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "heap-use-after-free.*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ \[(\]?\[^/\]\[^\n\r]*(\n|\r\n|\r)" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.
- Optimization level is part of the scenario, so harmless-looking scheduling or folding changes can invalidate the expected signal.

## Test and Build Signals
- Harness mode: `run`.
- Build options/signals: `/* { dg-options "-fno-builtin-malloc -fno-builtin-free" } */`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "heap-use-after-free.*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ \[(\]?\[^/\]\[^\n\r]*(\n|\r\n|\r)" } */`.
- Target gating: `/* { dg-skip-if "" { *-*-* } { "*" } { "-O2" } } */`.
