# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/asan-rlimit-mmap-test-1.c

## Purpose
This HWAddressSanitizer execution test intentionally triggers a tagged-memory failure in `asan-rlimit-mmap-test-1.c` so the testsuite can verify runtime detection, report shape, and stack/allocation annotations.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `main`.
- User-defined types and data shapes: `struct rlimit`.
- Global state/declarations that carry the test condition: `static volatile void *x`.

## Control Flow
The file is organized around `main`, which contains the entire test scenario. Conditional branches appear 1 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. Execution is expected to terminate abnormally once the faulty memory access or sanitizer-detected condition is reached, so the “interesting” path is the failure path itself.

## Dependencies
- Direct includes: `<stdlib.h>`, `<assert.h>`, `<sys/time.h>`, `<sys/resource.h>`.
- Target/runtime prerequisites from `dg-require-effective-target`: `hwaddress_exec`, `hw`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Runtime integration is checked via expected stdout/stderr fragments like `ERROR: Failed to mmap`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- Target gating matters; different back ends, ABIs, or runtime libraries may expose unsupported features or slightly different behavior from the configuration this test assumes.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `run { target setrlimit`.
- Effective-target checks gate execution/compilation on: `hwaddress_exec`, `hw`.
- The harness expects failure rather than normal completion, so a successful exit would actually indicate missing instrumentation or a broken reproducer.
- Run-time success criteria include matching stderr/stdout fragments recorded through `dg-output` directives.
