# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/asan-pr70541.c

## Purpose
This HWAddressSanitizer execution test intentionally triggers a tagged-memory failure in `asan-pr70541.c` so the testsuite can verify runtime detection, report shape, and stack/allocation annotations.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`, `main`.
- User-defined types and data shapes: `struct Simple`.
- Global state/declarations that carry the test condition: `int value`.
- External interfaces the file depends on: `malloc`, `free`.

## Control Flow
The source is split across 2 functions (f, main), each modeling a separate test case or helper path. Execution is expected to terminate abnormally once the faulty memory access or sanitizer-detected condition is reached, so the “interesting” path is the failure path itself.

## Dependencies
- Direct includes: `<stdio.h>`.
- Target/runtime prerequisites from `dg-require-effective-target`: `hwaddress_exec`.
- Compilation flags pinned by the test: `-fno-builtin-malloc -fno-builtin-free`.
- Link-time or runtime symbols expected from elsewhere: `malloc`, `free`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Runtime integration is checked via expected stdout/stderr fragments like `HWAddressSanitizer: tag-mismatch on address 0x\[0-9a-f\]*.*`, `READ of size 4 at 0x\[0-9a-f\]* tags: \[\[:xdigit:\]\]\[\[:x...`, `freed by thread T0 here:.*`, `previously allocated by thread T0 here:`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- Target gating matters; different back ends, ABIs, or runtime libraries may expose unsupported features or slightly different behavior from the configuration this test assumes.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `run`.
- Pinned build flags: `-fno-builtin-malloc -fno-builtin-free`.
- Effective-target checks gate execution/compilation on: `hwaddress_exec`.
- The harness expects failure rather than normal completion, so a successful exit would actually indicate missing instrumentation or a broken reproducer.
- Run-time success criteria include matching stderr/stdout fragments recorded through `dg-output` directives.
