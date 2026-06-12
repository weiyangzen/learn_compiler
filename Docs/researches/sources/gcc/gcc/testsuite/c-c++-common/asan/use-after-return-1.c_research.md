# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/use-after-return-1.c

## Purpose
Exercises GCC's AddressSanitizer testsuite case encoded in `use-after-return-1.c`. The test is expected to execute under DejaGnu rather than only compile. Failure is intentional and part of the expected sanitizer or runtime signal. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `Func2`, `main`.
- Attribute-related surface: `__attribute__`.
- Headers pulled in by the test: `stdio.h`, `pthread.h`.

## Control Flow
Execution is intentionally small and usually funnels through `main`, with the test succeeding only when ASan reports the expected runtime condition or stack trace pattern.

## Dependencies
- Direct source dependencies: `stdio.h`, `pthread.h`.
- Runtime environment dependencies are injected by the harness via `/* { dg-set-target-env-var ASAN_OPTIONS "color=never detect_stack_use_after_return=1" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asan/use-after-return-1.c`, so exact source spelling and line placement are part of the contract.
- Runtime integration is verified through failure/output expectations such as `/* { dg-shouldfail "asan" } */`; `/* { dg-output "WRITE of size 1 at .* thread T0.*" } */`; `/* { dg-output "    #0.*(Func2)?.*use-after-return-1.(c:31)?.*" } */`.
- This case also integrates with libasan or GCC sanitizer lowering, so both compiler instrumentation and runtime reporting formats matter.

## Risks
- Runtime-output regexes couple the test to sanitizer wording, symbolization, and line-number stability, especially across platforms and debug formats.

## Test and Build Signals
- Harness mode: `run`.
- Failure/output expectations: `/* { dg-shouldfail "asan" } */`; `/* { dg-output "WRITE of size 1 at .* thread T0.*" } */`; `/* { dg-output "    #0.*(Func2)?.*use-after-return-1.(c:31)?.*" } */`; `/* { dg-output "is located in stack of thread T0 at offset.*" } */`.
