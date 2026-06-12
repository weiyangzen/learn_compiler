# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/stack-overflow-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `stack-overflow-1.c`. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal.

## Important APIs and Data Structures
- Functions under test: `main`.
- File-scope state worth noticing: `volatile int ten = 10;`.

## Control Flow
Execution is intentionally small and usually funnels through `main`, with the test succeeding only when ASan reports the expected runtime condition or stack trace pattern.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-fno-builtin-memset" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/stack-overflow-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "READ of size 1 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*stack-overflow-1.c:16|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\]).*(\n|\r\n|\r)" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.

## Test and Build Signals
- Harness mode: `run`.
- Build options/signals: `/* { dg-options "-fno-builtin-memset" } */`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "READ of size 1 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r)" } */`; `/* { dg-output "    #0 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*stack-overflow-1.c:16|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\]).*(\n|\r\n|\r)" } */`; `/* { dg-output "\[^\n\r]*Address 0x\[0-9a-f\]+ is located in stack of thread T0.*(\n|\r\n|\r)" */`.
