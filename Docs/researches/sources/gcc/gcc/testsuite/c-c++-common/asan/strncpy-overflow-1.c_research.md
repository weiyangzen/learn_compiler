# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/strncpy-overflow-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `strncpy-overflow-1.c`. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal.

## Important APIs and Data Structures
- Functions under test: `main`.
- Headers pulled in by the test: `string.h`, `stdlib.h`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Direct source dependencies: `string.h`, `stdlib.h`.
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-fno-builtin-malloc -fno-builtin-strncpy" } */`; `/* { dg-additional-options "-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin* } } */`.
- Target gating matters: `/* { dg-additional-options "-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin* } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/strncpy-overflow-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "WRITE of size \[0-9\]* at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ +(in _*(interceptor_|wrap_|)strncpy|\[(\])\[^\n\r]*(\n|\r\n|\r)" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `run`.
- Build options/signals: `/* { dg-options "-fno-builtin-malloc -fno-builtin-strncpy" } */`; `/* { dg-additional-options "-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin* } } */`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "WRITE of size \[0-9\]* at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ +(in _*(interceptor_|wrap_|)strncpy|\[(\])\[^\n\r]*(\n|\r\n|\r)" } */`; `/* { dg-output "    #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*strncpy-overflow-1.c:12|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\]).*(\n|\r\n|\r)" } */`.
- Target gating: `/* { dg-additional-options "-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin* } } */`.
