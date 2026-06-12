# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/strlen-overflow-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `strlen-overflow-1.c`. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal. The interesting compiler surface is driven through builtins such as `__builtin_strlen`.

## Important APIs and Data Structures
- Functions under test: `main`.
- Builtin entry points: `__builtin_strlen`.
- Headers pulled in by the test: `sanitizer/asan_interface.h`.
- File-scope state worth noticing: `char a[2] = "0";`.

## Control Flow
Execution is intentionally small and usually funnels through `main`, with the test succeeding only when ASan reports the expected runtime condition or stack trace pattern.

## Dependencies
- Direct source dependencies: `sanitizer/asan_interface.h`.
- Target gating matters: `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/strlen-overflow-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "READ of size 2 at 0x\[0-9a-f\]+ thread T0.*(\n|\r\n|\r)" } */`; `/* { dg-output "    #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*strlen-overflow-1.c:19|\[^\n\r]*:0)|\[(\]).*(\n|\r\n|\r)" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `run`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "READ of size 2 at 0x\[0-9a-f\]+ thread T0.*(\n|\r\n|\r)" } */`; `/* { dg-output "    #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*strlen-overflow-1.c:19|\[^\n\r]*:0)|\[(\]).*(\n|\r\n|\r)" } */`; `/* { dg-output "\[^\n\r]*0x\[0-9a-f\]+ is located 0 bytes after global variable" } */`.
- Target gating: `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.
